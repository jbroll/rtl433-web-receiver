# Backlog

## The public broker gives every client full access with one shared token

The deployed bridge on apps (`weather.rkroll.com`, MQTTS on `0.0.0.0:8883`)
accepts a CONNECT with any username as long as the password matches the one
`AUTH_TOKEN` (`src/embedded-broker.js`, `aedes.authenticate`), and sets no
`authorizePublish` or `authorizeSubscribe`, so every connected client can read
and write `#`. One leaked sensor credential lets its holder publish as any
sensor and read every topic, and revoking it means rotating the token on every
sensor. Found by the 2026-10-07 host audit of apps.

Give each sensor its own credential (username plus token, checked in
`authenticate`) and topic ACLs: a sensor publishes only under its own prefix,
and only the bridge's internal client subscribes to `#`. Keep the shared token
working until every sensor has moved.
