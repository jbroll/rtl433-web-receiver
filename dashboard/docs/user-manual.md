# User manual

The page is a card grid. A gear button fixed in the lower-right corner opens
settings mode, which has three sections: Settings, Devices, and Log; clicking the
gear again returns to the cards. The gear is hidden while the card layout is being
edited. A status badge appears fixed in the lower-left corner only when something is
wrong — `no sources`, `reconnecting`, or `n/m live` — and disappears when every
source is live.

## Drag-and-drop in edit mode

In edit mode, press and drag a card's label to reorder cards, and a value
inside a card to reorder values within that card. A ghost of the card or value
follows the cursor, and the active drop zone highlights where it will land:
before the first card, between cards, in the gap between rows, or after the
last card. Dropping a card onto the slot it already sits in leaves it where it
is.

Edit mode blocks text selection, so a drag can't turn into a browser text
selection; the rename box still accepts its own text.

## Devices

One row per device: Model, ID, Reading (every field merged from messages seen
so far, since a device like the Acurite 5n1 splits its data across message
types), RSSI, Msgs, Age, an Alias box, and a Card checkbox.

The table sorts alphabetically by Model. Clicking a column header sorts by that
column, and clicking the sorted header again reverses it; an arrow marks which
column is in use. Model, ID, RSSI, Msgs, Age, and Alias sort. Reading does not,
since it is every field of a device run together, and neither does Card. A
device with no value in the sorted column goes last in both directions, so
reversing never buries the rows that do have one. Ascending Age is the most
recently heard device first. ID counts numerically rather than as text, so 5
comes before 396, and a device identified only by its channel sorts after every
device with an id. A header also sorts from the keyboard, with Enter or Space.
The choice is stored per browser under `rtl433.devicesort.v1` and survives a
reload.

The Reading column excludes the fields the page treats as metadata rather than
a sensor value: `model`, `id`, `channel`, `protocol`, `rssi`, `duration`,
`mic`, `message_type`, `sequence_num`, `time`, `count`, and `build`. A value in
the merge can come from an earlier message than the row's own Age, which
tracks the newest message regardless of which fields it carried; a value can
therefore be older than the age column shows.

The Alias box names that device's card, the same name double-clicking the card
label sets; both post to `<topic>/$alias`, so a name assigned in either place
is visible to every viewer. Emptying the box posts `""`, which removes the
alias and puts the topic's own key back as the name. The box only trims and
posts on blur or Enter, not on every keystroke, so a trailing or leading space
can be typed while editing.

A new device gets no card. The Card checkbox is how it gets one, and it reads
the same setting the ✕ on a card writes, so a device hidden from the cards view
shows unchecked here. The ✕ only hides; since a hidden card is not drawn at all,
this checkbox is the only way to bring one back. This is what keeps decodes from
protocols nobody owns, which arrive on any 433 MHz receiver, off the dashboard
by default.

The table rebuilds every second but holds still while a text box or a select
in it has focus, so an entry in progress is never interrupted. Only the section on
screen is rebuilt; switching to one draws it.

Under each device is one row per reading, carrying that reading's current
value and a select for its display mode. This is where a card's contents are
chosen; the card's own edit mode only arranges what is already there.

Every reading has three display modes: Shown puts it in the card body at full
size, Bottom puts it small and labelled along the bottom-left edge (mirroring
the age at bottom-right, which is where a battery flag belongs), and Hidden
drops it. rtl_433's status fields (`battery_ok`, `test`, `tamper`, and the
rest) start at Bottom; everything else starts Shown.

## Log

Raw messages as they arrive, newest first, capped at 200 rows in the browser.
The device keeps no history of its own, so the Log starts empty on every page
load — nothing before the page connected can be replayed into it.

## Cards

The cards view lays every device whose card is checked in the device table on a
grid of square cells. Two number inputs in edit mode set the columns and rows,
6 × 4 by default and 1–24 each; the cell side is whichever of width ÷ columns
and height ÷ rows is smaller, so the grid fits on screen with margin on the
other axis.

A narrow window draws fewer columns than the setting asks for. Below 110px a
cell stops being legible, so the page divides the width it has by 110 and draws
that many columns, never more than the setting. A 390px phone gets 3 columns
rather than 6. The cell is then sized from the width alone and the page scrolls,
rather than shrinking every cell until all the rows fit. The setting itself does
not change: widening the window brings the other columns back, and saving the
layout from a phone writes the columns you set, not the columns it drew.

A card spans whole cells. On first detection it is sized to hold its visible
readings one per cell, in the most compact rectangle: one reading gives 1×1,
three or four give 2×2, seven through nine give 3×3. Dragging the corner
handle in edit mode resizes it, snapped to whole cells, from 1×1 up to the
grid's own dimensions, or up to the columns actually drawn if a narrow window
capped them. A card stored wider than the window draws keeps its stored width
unless the drag itself narrows it. Every reading on the page takes one size:
the largest that still fits the tightest value box, whether that box runs out
of width or of height. A card holding two readings reads at the same size as a card of five
beside it, so a small card packed with readings sets the size for the page.
Cards that do not fit in the set number of rows render below the fold.

Layout is per browser, in localStorage under `rtl433.dashboard.v1`: the grid size,
the card order, which cards are hidden, and per card a size in cells, the
value order, and which values are hidden or at the bottom. No name is stored
there; a card's name is the published alias, or the device's key if none is
set. Layout is never sent to the device by default, so two browsers can
arrange the same receiver differently.

A receiver can also hold one site-default layout, at `$layout`, keyed by
`model/id` rather than by the full device topic, so the same layout fits any
browser reading that receiver. The clock, sun, moon and weather cards travel
with it too, under their own names: they are computed from the location and
time zone the receiver stores, so every browser derives the same four.
**Save as default layout**
(next to Forget layouts, visible only when the served receiver is one of
the dashboard's connected sources) posts the current arrangement there, and
the page's current units with it (see [Settings](#settings)).
**Load default layout** (visible once one has been read from the receiver
serving this page) replaces the current arrangement with it, after a
confirmation prompt. A genuinely fresh browser — nothing in localStorage
yet — applies the serving receiver's `$layout` automatically on first load,
so a new user does not start from a blank grid if the receiver already has
a saved default. Auto-apply also un-hides any device card whose model is
covered by the template and was not hidden when the template was saved.

Loading a default layout moves only the cards it names. A card for a device
that has gone quiet, or one saved by an older dashboard, stays where it is
rather than being pushed to the end of the grid.

A card the user showed or renamed is kept even after its device goes quiet, so
a sensor that returns finds its card as it left it. A card that was never
shown is dropped once its device is gone from the table, which is what keeps a
band full of one-off false decodes from growing the stored layout without
limit. That only happens while the source is still delivering other devices —
a receiver that is unreachable, or one whose page has only just opened, says
nothing about which of its devices are gone.

Forget layouts, in edit mode, clears the lot after a confirmation prompt. The
devices on screen at the time keep their cards; only ones seen afterwards
start hidden.

The receiver's own card turns its border red, and reddens the `radio ok` and
`noise` readings and marks each with a warning icon (⚠), when `radio ok` reads
0 or the noise floor reads at or below about -120 dBm — the radio refusing
mode changes reads at or below its own measurement floor, so a below-floor
reading is a fault, not a quiet band.

## Cards edit mode

The pencil button opens edit mode, which arranges the card and nothing else:
cards drag to reorder, values drag to reorder within their card, the corner
handle resizes, ✕ hides the card, and double-clicking the label renames it (and
posts the alias). A card shows the same values in edit mode as out of it; what
appears is the card's own controls. A hidden card is not drawn in either mode,
so the Devices section's checkbox is what brings one back. A long
device name in the label ellipsizes rather than overflowing the card; readings
round to one or two decimal places for display, without changing the stored
values.

## Settings

The Devices section opens with the Settings section collapsed. A collapsed Settings
shows only its summary line; expanding it reveals the controls.

**Decimals** selects how many decimal places a card displays, from 0 to 5.
Every reading shows exactly that many places, so at 1 decimal `72` reads
`72.0`.

Reading text on every card shares one size, set so each value's widest
expected reading fits its box. A reading changing length, from `9.0` to
`104.6`, does not resize the page. A reading wider than its unit's expected
range shrinks the page once, and the page stays sized for that reading until
it reloads.

**Units** chooses between Metric, Imperial, and Custom. Metric is the default.
Imperial converts temperature to °F, rain to inches, and wind speed to mi/h;
pressure stays in hPa, the metric value.
Custom exposes four selects — Temperature (°C/°F), Rain (mm/in), Wind
(km/h/mi/h/m/s), and Pressure (hPa/kPa) — that each apply independently.

Conversion runs at display time only. Temperature, rain, wind, and pressure
are each converted through a canonical unit (°C, mm, km/h, hPa), so any
source unit composes with any display unit. The stored readings in `devices`
are never modified; a Celsius reading stays Celsius in the device object and
receives an °F conversion only when rendered.

Units and decimals are per browser, and a change to either is also published to
the receiver serving the page, at `$units`, when that receiver is one of the
dashboard's sources. A browser where nobody has chosen units — a fresh private
window, or a visitor opening the receiver for the first time — takes what the
receiver publishes, so it shows the owner's units rather than the metric
default. The first unit change made in that browser ends that, and the stored
choice stands from then on. Setting a location is not a unit choice and leaves
the receiver's units in force.

**Theme** chooses between System, Auto, Light, and Dark. Auto is the default on
a browser that has never held dashboard settings; a browser upgrading from a
version without this setting stays on System, so a dashboard already in use
does not change appearance on its own.

System follows the operating system's light or dark preference, which is what
the dashboard did before this setting existed. Light and Dark are fixed. Auto
follows the sun at the dashboard's location: dark once the sun is more than 6°
below the horizon, light otherwise. That is the civil twilight boundary, the
same one the sun card reports as `civil_dawn` and `civil_dusk`, so the screen
stays light through the usable twilight after sunset rather than darkening the
moment the sun touches the horizon.

Auto needs a location. With none set and none published by a source, it behaves
as System. The theme is per browser and is never published to the receiver.

Two things follow for a page the receiver does not serve, which is every load of
the mobile app and any dashboard opened from a file or a different host. Its
units are local to that client and are never published, because the POST is gated
on the origin being one of the sources. And it adopts nothing from a receiver
that has never been given units: a receiver with an empty store sends no `$units`
frame at all and answers `GET /$units` with `404`, so the client keeps the metric
default. Set the units once from the receiver's own page and every other client
picks them up on its next connection.

**Save as default layout** publishes the page's current units alongside the card
arrangement, so a receiver nobody has ever changed the units on still ends up
with some. It is the same `$units` write a unit change makes, under the same
same-origin gate the button itself is shown under.

## Location

The Settings section carries a location, which the information feed cards need
and nothing else uses. The page makes no third-party request until one is set.

Type a place name and press Enter or Search to look it up through
OpenStreetMap's Nominatim, then pick from the results. There is no search as you
type, because Nominatim's usage policy rules it out. You can also type a latitude
and longitude directly, or drag the pin on the map. "Use my location" appears
only on an origin the browser counts as secure, so it is absent on the page the
receiver serves over plain http on your LAN and present on localhost.

The time zone defaults to this device's. Choosing another moves the clock, the
sunrise and sunset times, and the forecast day names with it.

Setting the weather location pushes the local GMT offset to the receiver so
its daily rain counter resets at your midnight, not UTC midnight, and
publishes the location itself so other dashboards can pick it up. Both are
sent only when the location changes, and only from a page the receiver itself
serves; a DST transition leaves the reset boundary off by an hour until the
location is set again.

## Feed cards

Once a location is set, four cards appear alongside the sensor cards. They also
appear with no location of your own, if one of your sources has published one —
a dashboard loaded from the bridge gets the receiver's location and time zone
that way. Your own location always wins once you set it. They are ordinary
cards: drag them, resize them, rename them, and show, hide or move individual
values from the Devices section exactly as with a radio device.

**Weather** shows current conditions and seven forecast days, each day its own
value so you can keep the three you care about and hide the rest. Readings from
the nearest reporting station — temperature, humidity, wind, pressure — arrive
as ordinary readings, so the Units setting converts them like any sensor. It
refreshes every 15 minutes. Current conditions name the station and its distance
from your point — a station chosen by proximity can still be a long way off, so
the card says which one and how far, converting the distance with the Units
setting the same way the readings themselves do.

Weather comes from the National Weather Service, which covers the United States
only. Elsewhere the card says so and stops asking; the other three cards work
anywhere.

**Sun** opens on a dial: the day drawn as an arc with the twilight bands under
the horizon, a marker at where the sun is now, and sunrise and sunset written
below it. Solar noon, the three twilights and day length sit beside it as
ordinary values.

**Moon** opens the same way: the disc drawn with its terminator, moonrise and
moonset beside it, and the phase and how much is lit underneath.

Because each dial already carries its rise and set times, those two values start
hidden on the card. They are still listed on the Devices section, so set either back
to shown if you would rather read them as numbers.

Both cards are computed here from your latitude, longitude and the date, so they
need no network at all. In polar summer or winter the dial says "up all day" or
"down all day", and a time that does not occur reads as a dash.

**Clock** shows the time in the chosen zone as two values: `local_time_12` in 12-hour form with AM/PM, and `local_time_24` in 24-hour form. Only the 12-hour value appears on the card by default. Choose `shown` for `local_time_24` in the Devices section if you want the 24-hour value as well, or hide `local_time_12` to see only the 24-hour clock. The value's header shows a three-letter zone abbreviation such as PDT or MST. The card also shows the date, UTC offset, time-zone name, and whether daylight saving is in effect. The offset is exact. The DST flag is worked out by comparing the current offset against the smallest that zone uses across the year, which is right for the ordinary cases and wrong for a zone that changed its rules mid-year.

A feed card shows no age, because the values are computed fresh. Weather does
show one: it is how old the fetched data is. If a fetch fails the card keeps its
last good values and says nothing about the failure — read that in the Settings
section under Feeds, which lists each feed with its state, the last error and when
it will try again. Results are cached, so reopening the page paints immediately
without refetching.

A feed that reports its data will never exist for your location, such as
Weather outside the United States, still says so on the card, since that
explains an empty card rather than reporting an outage.

## Sources

With no sources configured the dashboard reads the origin it was served from and
adopts it automatically, whether that origin is on the local network or a public
deploy such as a bridge published at a domain. The settings panel adds and removes
further base URLs, stored in `localStorage` under `rtl433.sources.v1` beside the
layout.

A base URL is an origin with no trailing slash: `http://rtl433-a1b2c3.local` or
`http://bridge.local:8080`. Each gets its own SSE stream and reconnects on its own, so
one source being down does not affect another. A stream that delivers nothing for 3
minutes is treated as dead and reopened, which catches a receiver that lost power or a
tablet whose Wi-Fi dropped without closing the connection. A dot beside each URL shows
that source's connection state.

Inside the native Android or iOS shell, a plain `http://` source must be on the local
network: a private, link-local, or CGNAT address, `localhost`, a bare hostname, or one
ending in `.local`, `.lan`, `.home.arpa`, or `.ts.net`. A public `http://` host is
refused there, and the input is marked invalid with a toast explaining why. An
`https://` source is never restricted this way, on any build, since TLS is what the
guard exists to require in place of. In the plain browser or the PWA build the guard
does not apply at all — nothing there needs scoping the way the Android WebView's
cleartext permission does. This is a UI guard, not a platform control; it does not, by
itself, stop a redirect from a local host to a remote one, native plugin traffic, or a
`ws://` connection.

Two sources publishing the same topic stay two devices with two cards. Removing a source
drops its devices and its cards; re-adding it starts them from defaults again.

A source on another origin has to allow the dashboard's origin. The receiver and the
bridge both answer `Access-Control-Allow-Origin: *`, so any build of the dashboard can
read either.

Inside the native app shell, a "Scan for receivers" button browses the LAN over mDNS and
lists services whose name starts with `rtl433-`; tap a result to add it as a source. The
button only appears in the app, not in a plain browser. Manual URL entry always works as a
fallback, including for a receiver built with a custom `MDNS_PREFIX`, which the scan won't
find.

## Bridges

The Settings section also shows the receiver's own MQTT push targets — where
*this* receiver sends its readings, the reverse of Sources' list of places
it reads from. Add a broker URL (`mqtt://host:port` or
`mqtts://host:port`) and an optional token, up to three at a time; a dot
shows whether each is currently connected. Removing one stops that push
immediately. This panel only appears when the dashboard is served by a
receiver — a standalone bridge or a dashboard build with no `/$mqtt` shows
nothing here. There's no way to see or edit a stored token; re-adding the
same url with a new token replaces it.

Adding and removing both report what happened. An add that the receiver
rejects marks the URL field invalid and shows "Add failed. Check the URL and
try again." `/$mqtt/remove` answers `404` when it removed nothing and `204`
when it removed something; a `404` (or any other failed request) leaves the
row in place and shows "Remove failed for <url>." The common cause is the
build-flag broker (`MQTT_BROKER_URL`): it's always in the list this panel
shows but can never be removed through it, so removing it always `404`s
(see `receiver/docs/install.md`'s "Publishing to a remote broker"). A `404`
can also mean a rare NVS-persist failure after rollback, where the bridge is
still live, so that message does not claim the URL is gone. A success is
silent.

## Feeds

Below Bridges, the Settings section lists the four feed cards and what each one is
doing: `ok`, `waiting`, `failed`, or `not available here`. A failed feed shows
the error the provider returned and when the next attempt is due, which climbs
from 30 minutes to 6 hours while it keeps failing.

This is the only place a feed failure appears. The card keeps its last good
values and says nothing, so an outage at the National Weather Service does not
put an error in front of everyone looking at the dashboard.

## Access token

A bridge started with `AUTH_TOKEN` rejects a `POST` with no matching
`Authorization: Bearer` header, `401`. The Settings section has a Write access
token field for the origin serving the dashboard; saving it there is what
lets a rename, a location save, and a units save reach that bridge. The
field is `type=password` and clears itself after Save, so the value never
sits in the page for a screenshot to catch, and it is stored in
`localStorage` under `rtl433.tokens.v1`, keyed by origin — a dashboard
pointed at two bridges holds two tokens, one per origin. Only the origin
serving the page is ever posted to, so only that origin's token is ever
attached; the field edits that origin's entry. Saving the field empty clears
the stored token rather than leaving it unchanged.

A `401` on a rename, a location save, or a units save shows as a toast
rather than only a console error.
