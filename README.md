# Gotify for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for [Gotify](https://gotify.net/) —
a self-hosted push notification server that sends and receives messages
in real time over WebSocket, with a web UI, an Android app and a CLI
client — for TerraMaster NAS devices running TOS 7.0+.

Gotify is a self-hosted push notification server: create an application
in the web UI to get a token, then send messages to it with a simple
HTTP request. All data lives in a single SQLite database, so no external
database is needed. Packaged from the official Gotify Docker image (MIT
license). The default login is admin / admin — change the password
immediately after the first login.

## Package contents

The submitted package (`gotify-fe2131art.tar.gz`, attached to this
repository's Releases) follows the TOS 7 Application Development Guide,
Chapter 9 (Docker Development) and contains exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `gotify-fe2131art.lang` | Multilingual listing text (26 languages) |
| `gotify-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`gotify/server:3.2.0` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. The image is a single
static Go binary that runs as root by design and stores everything —
applications, tokens, users and message history — in the SQLite database
at `/app/data/gotify.db`, mounted from the app's data folder. The image
ships its own healthcheck (`curl --fail http://localhost:$GOTIFY_SERVER_PORT/health`),
which the package repeats in the compose file; `/health` answers 200
with `{"health":"green","database":"green"}` as soon as the server is
up, before any login.

Web UI port: **18099** (host) → 80 (container). The web UI, REST API
and WebSocket all share this one port.

## Rebuilding

`build_packages.py` rebuilds the dual-architecture packages from
`src/gotify/` (same builder the upstream packaging used):

```sh
python3 build_packages.py [--publisher "Developer Name"]
```

The publisher must match the developer name registered on the TOS
Developer Platform.
