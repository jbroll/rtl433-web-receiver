# Architecture

## Modules

- `src/topic.js` — filter and topic matching. No I/O, no state.
- `src/cache.js` — the last message per topic, an in-memory `Map`.
- `src/broker.js` — the one MQTT connection: subscribes, publishes, reports
  whether it is connected and whether it is subscribed.
- `src/sse.js` — one SSE stream's lifetime: the response headers, the
  keepalive timer, filtering outgoing messages, closing.
- `src/server.js` — routes HTTP requests to the cache, the broker, and
  `sse.js`; owns the set of open streams. `GET /` is carved out ahead of
  topic routing to optionally serve a dashboard build — never a real topic,
  since `topic.js` rejects the empty string.
- `src/start.js` — the two-phase startup wiring: `connectStartupBroker`
  connects the broker and cache, wiring a `bridge?.broadcast` guard closed
  over a `bridge` variable that is not set yet; `finishStartupBridge` builds
  the bridge and assigns it, closing the window. Used by both
  `bin/mqtt-http-bridge.js` and the test helpers, so the guard has one home.
- `bin/mqtt-http-bridge.js` — reads config, calls `start.js`, starts
  listening, handles shutdown.

`public/index.html`, what `DASHBOARD_HTML` points at, is written by
`dashboard/`'s own build (`npm run build:bridge` there), not by anything in
the bridge. The bridge only reads the file; not part of the request path.

## Caching everything

The bridge subscribes to `#` on connect and caches every message it
receives in `cache.js`, keyed by topic. That is what lets a `GET` answer
without a round trip to the broker, and what lets a new SSE subscriber be
replayed with the current state of every topic it's watching on connect,
rather than waiting for the next publish.

`#` never matches a topic whose first segment starts with `$` — the same MQTT
rule `matchFilter` enforces for SSE filters and cache scans. `connectBroker`
subscribes to `#` plus `DOLLAR_TOPICS`, an explicit list of the `$`-leading
topic names the binding uses (`$tz` today), in one `subscribe` call so
`broker.subscribed` resolves only once every topic in it is granted.

Subscribing to `#` means the cache grows with every topic the broker carries,
not just the ones a client is watching, which doesn't scale to a busy broker.
`MAX_SSE_CLIENTS` and `MAX_SSE_FILTERS` bound what the cache costs to serve,
which relieves part of the pressure without changing what the cache itself
holds.

The broker is the only writer of the cache. A `POST` publishes and then waits
for the broker to echo the message back over the `#` subscription before it
answers `204`, so a `GET` right after a `204` reads what was posted, the
cache stays in the broker's own order, and a subscriber that connects after a
`POST` sees the message once rather than twice.

An echo answers a `POST` only when its payload is the bytes that `POST`
published. Matching on the topic alone let the first message on a topic answer
every `POST` waiting on it, so two `POST`s in flight at once could each be
answered by the other's echo, and a foreign publisher's message could answer a
publish the broker never took. Identical bytes from another publisher still
answer: the cache then holds exactly what the waiter published.

That still lets a `204` answer a publish the broker actually lost: another
publisher sending the same bytes to that topic inside the wait answers it
instead, and the same match can fire across a reconnect, when the retained
replay of the waiter's own earlier message matches the bytes still waiting.
Closing it needs QoS 1 and a match on the packet identifier instead of
payload bytes, which was rejected: it changes the cache-write ordering the
design rests on, since the echo is what confirms a publish and the broker is
meant to be the only writer of the cache.

Writing the payload locally as well was the alternative, and answers sooner.
It also puts a second writer on the cache: a late echo of an earlier publish
lands on top of a newer local write, and a `GET` after a `204` goes
backwards. Measured over a 40 ms link, two sequential `POST`s to one topic
made a `GET` return the new value, then the old one, then the new one again.

Waiting for the echo also means a publisher's throughput is bounded by the
link's round trip rather than by the bridge, since each `POST` sits until its
own echo comes back before answering; a publish the broker never echoes holds
the request the full wait before the `503` below.

The wait is bounded by `ECHO_TIMEOUT_MS` in `src/broker.js`, 5 seconds, after
which the `POST` is `503`. A broker on the same network echoes in a
millisecond or two; 5 seconds covers a connection dropping and being remade,
which takes one 2-second reconnect interval plus the round trips to connect
and resubscribe. It is also the only bound on a publish at QoS 0: `publish`
does not fail when the client is offline, it queues the packet and calls back
whenever a broker reappears, which was measured at 5967 ms with the request
held open and no status the whole time.

## Broadcasting to SSE clients

`server.js` builds one frame per broadcast message and one per replayed
topic, not one per client: `data: ${JSON.stringify({ topic, payload:
decode(payload), ...(deleted && { deleted: true }) })}\n\n`, using `decode`
from `sse.js`. Every matching client writes that same string. A client only
decides whether it matches; `sse.js`'s `matches(topic)` tests the stream's
filters against a topic and `write(frame)` puts bytes on the wire, so
filtering never touches the frame and building the frame never touches a
client's filters.

The payload is parsed and re-stringified rather than spliced into the frame as
the raw text that arrived. Splicing would skip the round trip, but it would also
change the bytes on the wire: parsing and stringifying normalises whitespace,
number forms, and duplicate keys, so a subscriber would see the publisher's
exact text where today it sees a normalised form.

The `deleted` flag comes from `cacheMessage`'s return value (`src/broker.js`),
which `bin/mqtt-http-bridge.js`'s `onMessage` passes through to `broadcast`
alongside the topic and payload it always carried.

A stream's filters are fixed at connect time (see "Filters are fixed per
connection" below), so `openStream` splits each filter into segments once,
at construction, instead of on every message.

Replay, on a new subscriber's connect, walks `cache.entries()` once in
insertion order and writes a frame for each topic the stream matches, skipping
any whose cached payload is zero-length. That replaces a pass per filter with
a set tracking which topics had already gone out; a topic matching two
filters still arrives once, because it is visited once. Replay order is
therefore cache insertion order, not filter order. Nothing in `binding.md`
promises an order, but this is a behavior change from before.

Skipping empty payloads in replay keeps a deleted topic's `GET` answer and its
`/events` replay in agreement: both now say the topic does not exist, where
before a deletion seen live would still be replayed to a later subscriber as
an empty message.

## Announcing departed topics on reconnect

MQTT 3.1.1 gives no signal for when retained replay after a `SUBACK` is
done; a broker is free to send it before or after. `connectBroker`
(`src/broker.js`) works around this with a quiet-period guess: on every
`connect`, it remembers the previous cache's topics as `rebuild.missing`,
removes each as its message arrives, and arms a `CACHE_SETTLE_MS` timer that
re-arms on every message. Once the timer fires without a re-arm, whatever is
still in `rebuild.missing` no longer exists and is broadcast as a `deleted`
frame to every open SSE stream.

The timer has to survive a gap *inside* the replay, not just a slow replay
overall, because it re-arms on each message. `CACHE_SETTLE_MS` used to be
200 ms, which is exactly `TCP_RTO_MIN` on Linux — a single lost segment
could open a gap that size — and is also short enough for ordinary
broker-side stalls: mosquitto reading a large on-disk retained store, or a
clustered or bridged broker fetching retained state from a peer before it
starts replaying. The two outcomes are not symmetric: a late announcement
costs nothing, since the frame is advisory and no subscriber blocks on it;
an early one is the only defect the design has, briefly asserting a topic
gone that is about to be corrected by its own arrival. `CACHE_SETTLE_MS` is
set to 3000 ms accordingly, favoring the failure mode with a real cost.

A stream that opens during the settle window is `ready()` from `SUBACK`
onward, so it receives `deleted` frames alongside everyone else — including
for topics it never saw a message for, since it wasn't connected before the
drop. A topic already marked deleted while still connected also stays in
the cache as an empty entry (see "Payloads stay bytes" below), so it is
counted as missing at the next reconnect and announced deleted a second
time; harmless, since the frame is advisory.

## Payloads stay bytes

A payload is a `Buffer` from the moment it is read, whether from a `POST`
body or from the broker, and that is what the cache holds and what a `GET`
writes back. The bridge subscribes to `#`, so it sees payloads from every
other publisher on the broker too, and decoding them to UTF-8 would replace
any byte that is not valid UTF-8 with U+FFFD. The one place a payload
becomes text is the SSE frame in `src/sse.js`, which is JSON and has no
other choice.

`cacheMessage` (`src/broker.js`) reports what it did, `'set'` or `'deleted'`,
which `bin/mqtt-http-bridge.js` passes to `broadcast` to mark the SSE frame
for a topic going away (see "Broadcasting to SSE clients" above). A
zero-length payload whose packet carries the retain flag is an explicit MQTT
delete: the entry is removed from the cache and `cacheMessage` returns
`'deleted'`. A broker replays every non-empty retained message with the
retain flag set, but it never stores or replays a zero-length message as
retained, so this branch only fires from a direct `cacheMessage` call, not
from a live broker.

A broker clears the retain flag on messages it forwards to an already
established subscription, so a retained delete seen live is indistinguishable
at the packet level from a foreign publisher's ordinary non-retained empty
message — both arrive as a zero-length payload with the retain flag cleared.
`cacheMessage` falls back to whether the topic already held a non-empty
message: a zero-length payload that follows one is treated as `'deleted'`,
one that doesn't is an ordinary empty message and returns `'set'`. Either way
the cache is set to the empty payload, not cleared — the topic stays a
distinct "empty message" entry rather than one the bridge has forgotten. A
`GET` reads `404` for that entry the same as for a topic with no entry at
all, so a genuine retained delete stays cached as an empty message, not
cleared out, until the next reconnect rebuilds the cache from the broker's
actual retained set.

This fallback misreads a foreign publisher's non-retained empty message that
happens to follow real content as a deletion, the same ambiguity that masks a
topic's retained message below; it cannot be resolved by caching alone. MQTT
5's retain-as-published subscription option would tell the two apart, but
`aedes`, what the embedded broker runs, is MQTT 3.1.1 only, so that fix was
rejected.

An empty body is never a valid message, and `binding.md` defines `404` for a
topic with no message, so a `GET` of either an actual delete or an ordinary
empty message answers the same way. A foreign publisher's non-retained empty
message therefore reads as `404` even while the broker still holds that
topic's own retained message, until a later message overwrites the cache
entry or the connection is remade and the cache is rebuilt from the broker's
actual retained set. The bridge cannot see that set without resubscribing, so
this is a standing gap, not just a stale-until-reconnect one.

A `GET` of a topic whose cached payload is empty is `404`, not a `200` with an
empty body, because an empty body is not the JSON a `200` promises and a
client parsing it gets a syntax error instead of a missing message. That makes
the two ways a retained delete can be seen — live, and at reconnect — answer
the same.

The cache is emptied on every `connect`, before the `#` subscription is
made. What it holds came from the last connection, and a broker that has
restarted, or a different one at the same address, has its own retained set.
Keeping the old entries would serve a `200` for every topic the old broker
held, forever.

On a broker with a large topic space this is a real memory cost: the cache
holds one entry per topic ever seen, for the life of the process, whether or
not anyone is watching it. It is the first thing to revisit if the bridge
needs to run against a busy broker.

## Starting without a broker

`connectBroker` returns as soon as the client object exists, without waiting
for a connection, and the `mqtt` client retries every two seconds until the
broker answers. So the bridge listens and answers `503` from the moment it
starts, whether or not the broker is up yet, and starts serving once it is.
Waiting for the first connection instead would leave a bridge supervised by
runit crash-looping until its broker came up.

The `#` subscription is made on every `connect` event. `broker.subscribed`
resolves the first time it succeeds; a broker that refuses the subscription
leaves it pending and reports the error, rather than leaving a bridge that
looks ready and caches nothing. Tests await it before publishing so the echo
they are waiting for cannot be missed.

`connected()` and `ready()` are separate on purpose. `connected()` reflects
CONNACK alone and answers `GET /-/status`, where the distinction is the point;
`ready()` also requires the `#` subscription to have landed, and is what the
HTTP `503` gates use, since a request that passes a CONNACK-only check can
still read a cache the bridge knows is stale. `mqtt.connect` is given
`resubscribe: false`: the manual `client.subscribe` above is the only thing
that ever re-subscribes `#`, on the first connect and every reconnect alike,
and `ready()` tracks its outcome directly rather than the client's own
(disabled) resubscribe bookkeeping.

`ready()` narrows the race between a request being gated and the broker
going away, rather than closing it: the check and the work it gates are still
separate steps, so a request can still pass `ready()` and then find the
broker gone before it finishes.

Connect, disconnect, and error are handed to `bin/mqtt-http-bridge.js`, the
one file that writes to the console. Without them a bridge whose password is
wrong answers `503` to every request and prints nothing after its startup
line.

Each is reported once per change: an error is reported only when it is not
the one already reported, and a successful subscription clears what was — a
subscribe refusal goes through the same check, so one that recurs on every
reconnect prints once rather than on every retry. The disconnect itself is
also reported once rather than on every failed retry, and the disconnect a
shutdown causes is not reported at all. A broker that is simply not there is
retried every two seconds, and printing each failure was 43,000 lines a day
saying the same thing.

The `ending` flag `report` checks is untestable: removing it fails no test,
because the race it guards against — an error arriving after `end()` but
before the client has actually torn down — is a timing window in the
underlying socket and TLS teardown that a test cannot force from outside.

The broker is named in those lines by protocol, host, and port only.
`mqtt.connect` accepts credentials in the URL, so printing `MQTT_URL`
verbatim put a password in the log of every service that ran the bridge;
`brokerLabel` in `src/config.js` is what every line uses instead.

## The embedded broker

`bin/mqtt-http-bridge.js` can start its own `aedes` broker before calling
`connectBroker`, in `src/embedded-broker.js`. `broker.js`, `cache.js`, and
`server.js` never know the difference — they only ever see "a broker at a
URL," the same as when `MQTT_URL` points at a broker running somewhere
else. That is what lets the whole tested `connectBroker` code path — echo
matching, reconnect, the cache rebuild on `connect` — apply unchanged to an
embedded broker.

Exactly one listener runs: plain MQTT on `127.0.0.1`, loopback only, or
public MQTTS on `0.0.0.0` with an `authenticate` hook requiring
`AUTH_TOKEN`. There is no mode that runs both. In the public-MQTTS case,
the bridge's own internal connection reaches the same public listener over
loopback (`0.0.0.0` already includes `127.0.0.1`) — the certificate is
issued for the public domain, not `127.0.0.1`, so `connectBroker` accepts
an optional `tls` option (`{ rejectUnauthorized: false }` in this one case)
to skip hostname verification for that self-connection specifically. Every
other caller leaves it unset and keeps today's behavior exactly.

`createAedes` makes `aedes` store a retained message synchronously. `aedes`
1.0 and later wait on a promise there, so a non-retained QoS 0 publish that
arrives in the same read overtakes the retained one, and `aedes` then takes
the retained one for a duplicate and never sends it to live subscribers. The
in-memory store has already finished when it returns, so nothing is skipped.
The test suite's broker comes from the same function.

`tlsCert` and `tlsKey` are read once at startup, then watched: certbot
renews every 60 days against a 90-day certificate lifetime, so a bridge
left running has to pick up the renewed pair without a restart. On a
change, `watchCertFiles` in `src/embedded-broker.js` debounces for a
second, rereads both files, and calls `server.setSecureContext({ cert,
key })`; a failed read or call is logged and the running context is kept,
since a debounce firing mid-write can catch a truncated file. Certbot
replaces the live symlink's target rather than editing it in place, so the
watch covers each path's directory and its resolved target's directory,
re-resolving after every reload to follow the renewal into a new archive
file.

## One token store shared by HTTP and MQTT

`src/token-store.js`'s `createTokenStore` is the only mutable piece of
config: everything else in `src/config.js` is read once at startup and
never changes. `bin/mqtt-http-bridge.js` builds one store and passes it to
both `createBridge` (the HTTP bearer check and `POST /-/auth/rotate`) and
`startEmbeddedBroker` (the MQTT `authenticate` hook), so a rotation through
either path is visible to both immediately — there is exactly one current
token, not two copies that can drift. `authenticate` calls `tokens.digest()`
inside the hook itself rather than closing over a value captured at start,
which is what makes a rotation take effect for the very next `CONNECT`
without restarting the embedded broker. The store caches the SHA-256 digest
of the current token alongside it and updates both together in `rotate()`,
so the HTTP and MQTT checks (`src/auth.js`'s `tokenMatches`) hash only the
incoming credential per request, not the expected token as well.

With `AUTH_TOKEN_PATH` set, `rotate()` also writes the new token to that
file (write-to-`.tmp`-then-`rename`, so a crash mid-write can't leave a
truncated file that locks an operator out at the next boot), and the store
reads it back at construction, ahead of `AUTH_TOKEN`. Without a path, a
rotated token is memory-only and does not survive a restart.

## Filters are fixed per connection

An SSE client's filters are set once, from the `f` query parameters at
connect time, and never change for that connection. A client that wants to
watch a different set of topics reconnects.

A subscription resource — `PATCH` a filter list on an open subscription —
was considered and dropped. It would mean the bridge holds server-side
state per client beyond the stream itself, and the receiver's planned
embedded implementation would have to hold the same state with far less
memory to do it in. Reconnecting costs a round trip; a `PATCH` endpoint
costs a second thing to keep consistent, on both implementations, for the
life of the project.

The same rule rejects tracking, per subscriber, which topic-value pairs
that subscriber has already seen, so a reconnect could resend only what
changed. It is the same per-client server-side state a `PATCH` endpoint
would have added, for the same reasons.

## Shutdown order

On `SIGINT` or `SIGTERM`, `bin/mqtt-http-bridge.js` runs one `async`
handler: close every open SSE stream, `await` the HTTP server closing, wait
for in-flight publishes to clear, `await broker.end()`, then
`await embedded?.close()`, and exit `0`. A `shuttingDown` flag makes a
second signal during that chain a no-op rather than a second teardown
racing the first.

`httpServer.close()` waits for all open connections to end before its
callback fires; an SSE stream is a connection held open indefinitely, so
closing the server first would hang for as long as any client stays
connected. Closing the streams first is what makes shutdown complete at
all. Measured with one SSE stream attached, the process exits about 20 ms
after the signal.

Node keeps a connection open while its request is in progress, so
`await httpServer.close()` already blocks until a `POST` awaiting
`broker.publish` gets its own `503` from the handler's echo-timeout path —
by the time the drain loop below runs, `waiting()` is normally already `0`.
The loop still matters for a `POST` whose client aborted the socket while
`broker.publish` was pending: `httpServer.close()` sees that connection end
and does not wait on it, but the echo wait inside the handler keeps running
regardless. `createBridge` exposes `waiting()` (`broker.waiting()`, a count
of topics with a waiter, not of pending requests) so the handler can poll
it and wait, up to one `ECHO_TIMEOUT_MS`, for it to reach zero before
ending the broker, so that abandoned publish settles instead of erroring
out from under `broker.end()`.

A `setTimeout(...).unref()` watchdog is armed before any of this starts and
calls `process.exit(1)` if the chain has not finished within
`BODY_IDLE_TIMEOUT_MS` plus `ECHO_TIMEOUT_MS` and a few seconds of margin —
`BODY_IDLE_TIMEOUT_MS` because a request stalled mid-body is the longest
wait `httpServer.close()` can legitimately be sitting on. Without the
watchdog, an `await` that never resolves — `httpServer.close()` on a server
with an untracked open connection, say — turns into a hang instead of a
nonzero exit, which is a process supervisor's cue to keep the wedged
process running rather than restart it. `unref()` keeps the timer from
being the reason the event loop stays alive once the real teardown
finishes first.

In `src/embedded-broker.js`, `close()` tracks every socket the `net`/`tls`
server accepts in a `Set`, removing each on its own `close` event. `close()`
calls `server.close()` first — which will not call back until every socket
the server tracks has closed, but does not block on that call itself — then
`aedes.close()`, then destroys whatever is still in the set once `aedes`
finishes. A socket that never sends `CONNECT` is not an aedes client, so
`aedes.close()` alone cannot be relied on to end it, and `server.close()`
would otherwise wait on it forever.
