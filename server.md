# Running a server

A KCDS server is a small native program with a Node.js host for your resources. It uses one port number, UDP for the game and TCP for
the resources' files, and appears in the in-game server browser once you turn its listing on ([The server browser](#the-server-browser)).

## Requirements

The server runs on Linux and in Docker. There is no Windows server package; players still play on Windows.

- Linux x64 with glibc 2.36 or newer and libcurl
- Node.js 22 or newer on `PATH`, with 26 LTS recommended (<https://nodejs.org/>)
- The server from the KCDS release your players use

Client and server must come from the same release. Each proves to the other that it is an official build of that release, so an older or
self-built client is refused at connection.

## Starting it

1. Download the Linux server, `KCDS-Server-<version>-linux.tar.gz`, from the download page and unpack it.
2. For any server players will reach over a LAN or the internet (listed or unlisted), get a free
   [Server token](#server-token) at <https://kcdsynced.com/host> and put it in `server.json` as
   `"serverToken"` or pass `KCDS_SERVER_TOKEN`. Without a token, the server runs only in
   [localhost development mode](#localhost-development-mode) on `127.0.0.1` / `::1`.
3. Run `./start-server.sh`. With a token and `"bind": "0.0.0.0"`, it listens on UDP port 7777 on all
   network interfaces, and on TCP 7777 for the resources' files.
4. For players outside your network, open 7777 for UDP and TCP in the firewall and forward both on your router. Without TCP the game
   still gets the files, over the game connection, only slower.

You can then type [console commands](#console-commands) into the server's terminal.

**Checking a download:** every file of a release (from 1.0.4) carries GitHub's build provenance: a signed record that the release
workflow of the public repository [KCD-Synced/KCDS](https://github.com/KCD-Synced/KCDS) built it from the release's commit. With the
GitHub CLI:

```text
gh attestation verify KCDS-Server-1.0.4-linux.tar.gz --repo KCD-Synced/KCDS
```

It answers with the workflow and the commit that built the file, or fails for a file that was changed or built anywhere else.
`SHA256SUMS.txt` and `SHA256SUMS-linux.txt` beside the downloads hold each file's checksum.

**Logs:** everything the terminal shows is also written to `logs/server.log`, next to `start-server.sh`. The log never fills the disk: at
20 MB the file becomes `server.log.1` (the one before `server.log.2`, and so on) and only 5 files are kept, so at most 100 MB. Change this
with environment variables when you start the server:

| Variable          | Default           | Meaning                                         |
| ----------------- | ----------------- | ----------------------------------------------- |
| `KCDS_LOG_FILE`   | `logs/server.log` | the log file; `off` writes none                 |
| `KCDS_LOG_MAX_MB` | `20`              | megabytes a file grows to before it is replaced |
| `KCDS_LOG_FILES`  | `5`               | files kept, the one being written included      |

If you start the server with its output sent to a file of your own (`./start-server.sh > my.log`), that file is not limited: use
`logs/server.log` instead, or `KCDS_LOG_FILE` to put the log where you want it.

**In Docker**, the server image runs the same server. Publish 7777 for UDP and TCP (`-p 7777:7777/udp -p 7777:7777/tcp`), pass your
server token with `-e KCDS_SERVER_TOKEN="kcds_srv_..."` (or `--env-file`), set the other settings with the `KCDS_SERVER_*`
variables or mount your `server.json` at `/opt/kcds/server.json`, and mount your resources over `/opt/kcds/resources`. See
[Containers](containers.md).

## Server token

Every non-localhost KCDS server — both listed and unlisted — needs a **Server Registration Token** to authenticate
with KCDS Master. The token is free and lets Master issue your server a short-lived signed lease so official KCDS
clients can verify your server before connecting.

### Getting a token

1. Open <https://kcdsynced.com/host> and sign in with your Discord account.
2. Make sure you are an active member of the official KCDS Discord server (the page shows an invite link and a
   re-check button if you have not joined yet).
3. Give the token a label (for example `EU RP #1`) and create it. The raw token (`kcds_srv_...`) is shown **once** —
   copy it right away.

You can keep up to 5 active tokens per Discord account, such as one per server.

### Configuring it

Either set `"serverToken"` in `server.json`:

```json
{
  "serverToken": "kcds_srv_...",
  "bind": "0.0.0.0",
  "port": 7777
}
```

or pass the `KCDS_SERVER_TOKEN` environment variable. Using the environment variable is recommended for Docker
(`--env-file` or `-e`) and `systemd` (`EnvironmentFile=` with `0600` permissions), because it keeps the secret out
of `server.json` and out of server backups:

```text
# systemd EnvironmentFile (/etc/kcds/server.env, chmod 600)
KCDS_SERVER_TOKEN=kcds_srv_...
```

> **Keep your server token secret.** Never share it, post it in logs or bug reports, or commit it to version
> control. Anyone with your token can register a server under your Discord operator account.

### Revoking, rotating and Discord membership

Manage your tokens at <https://kcdsynced.com/host>:

- **Revoking:** revoking a token stops renewal right away and shuts down any server currently running with it.
- **Rotating:** create a new token, update `KCDS_SERVER_TOKEN` or `server.json`, restart the server, and then revoke
  the old token.
- **KCDS Discord membership:** your Discord account must stay a member of the official KCDS Discord server. Leaving
  (or being removed from) the KCDS Discord suspends token renewal until you rejoin, and active servers lose their
  lease once it expires.

### Localhost development mode

A server started **without** a token runs in strict localhost mode for local development and testing:

- It only starts when bound to loopback (`127.0.0.1` or `::1`). Starting without a token on `0.0.0.0` or any
  non-loopback address refuses to start and directs you to <https://kcdsynced.com/host>.
- It accepts UDP traffic only from loopback (`127.0.0.1` / `::1`) and drops all remote packets.
- Outbound Master registration and server-browser traffic are disabled, so it cannot appear on the server list.
- Official KCDS clients only accept a server without a Master-signed lease when connecting directly to `127.0.0.1`
  or `::1`.

## Settings: server.json

All settings live in `server.json`, next to `start-server.sh`. Change it, then start the server again.

```json
{
  "port": 7777,
  "bind": "0.0.0.0",
  "level": "trosecko",
  "name": "Rattay Roleplay",
  "maxPlayers": 64,
  "password": "only for friends",
  "httpPort": 30120,
  "adminPort": 30121,
  "adminPassword": "a long owner password",
  "restartTimes": ["06:00", "18:00"]
}
```

If a setting is given in several places, the first of these wins:

1. the command line: `--port`, `--bind`, `--level`, `--node`, `--resource-host`, `--resources`, `--config <file>`. The older form,
   `./kcd2s-server <port> <bind> <level> [<node> <main.cjs> <resources>]`, still works.
2. its environment variable
3. `server.json`
4. the default

| Key                                   | Variable                           | Default                                    | Meaning                                                  |
| ------------------------------------- | ---------------------------------- | ------------------------------------------ | -------------------------------------------------------- |
| `port`                                | `KCDS_SERVER_PORT`                 | `7777`                                     | the UDP port, and TCP for the resources' files           |
| `bind`                                | `KCDS_SERVER_BIND`                 | `127.0.0.1` (`0.0.0.0` in the shipped file) | the interface; `0.0.0.0` means all. Any non-loopback address requires `serverToken` ([Server token](#server-token)); without one, only `127.0.0.1` / `::1` is allowed |
| `serverToken`                         | `KCDS_SERVER_TOKEN`                | none                                       | required for all non-localhost servers (listed and unlisted); get a free token at <https://kcdsynced.com/host> ([Server token](#server-token)). Never share or commit it |
| `level`                               | `KCDS_SERVER_LEVEL`                | `trosecko`                                 | `trosecko`, `kutnohorsko`, `klaster` or a World Architect custom map, `kcds_map_<name>` ([Custom maps](world-architect.md#custom-maps)); any other name stops the server at once. `klaster` needs a DLC, and a custom map comes to players with the resource World Architect exports; a player without the level is told in the browser |
| `maps`                                | `KCDS_SERVER_MAPS`                 | none                                       | more of the game's maps the same server runs, such as `["kutnohorsko"]` (the variable takes them comma separated); players start on `level`, and travel or `player.setMap` takes them to the others ([Several maps](world.md#several-maps-on-one-server)). An unknown map stops the server |
| `node`, `resourceHost`, `resources`   | `KCDS_NODE`, -, `KCDS_RESOURCES`   | from the start script                      | Node.js, the resource host (`runtime/.../main.cjs`) and the resources folder; without all three, no resources run |
| `name`                                | `KCDS_SERVER_NAME`                 | `KCDS server`                              | the browser name, up to 64 characters                    |
| `maxPlayers`                          | `KCDS_SERVER_MAX_PEERS`            | `32`                                       | most players at once, 1 to 1024                          |
| `password`                            | `KCDS_SERVER_PASSWORD`             | none                                       | see [Password](#password)                                |
| `requireDiscord`                      | `KCDS_REQUIRE_DISCORD`             | `off`                                      | see [Discord](#verified-discord-accounts)                |
| `master`                              | `KCDS_MASTER_URL`                  | `false` (not listed)                       | `true` lists the server in the server browser ([The server browser](#the-server-browser)); `false` keeps it unlisted (non-localhost servers still need `serverToken`). The older `"on"` and `"off"` still work |
| `publicAddress`                       | `KCDS_SERVER_PUBLIC_ADDRESS`       |                                            | the `host:port` players dial                             |
| `image`                               | `KCDS_SERVER_IMAGE_URL`            |                                            | the browser's card art, an `https://` address            |
| `description`                         | `KCDS_SERVER_DESCRIPTION`          |                                            | a short text players read when they open your server in the browser, up to about 300 characters |
| `tags`                                | `KCDS_SERVER_TAGS`                 |                                            | up to 8 tags from the fixed list, such as `["Roleplay", "Voice chat"]`; see [The server browser](#the-server-browser) |
| `website`                             | `KCDS_SERVER_WEBSITE`              |                                            | an `http://` or `https://` address the browser offers to open |
| `httpPort`, `httpBind`                | `KCDS_HTTP_PORT`, `KCDS_HTTP_BIND` | off, all interfaces                        | resources' HTTP routes and the [status API](#status-api) |
| `publicPlayerList`                    | `KCDS_PUBLIC_PLAYER_LIST`          | `true`                                     | `false` keeps `/players.json` private                    |
| `revealMap`                           | `KCDS_SERVER_REVEAL_MAP`           | `true`                                     | lifts the fog and discovers all places for all players. With `false`, players find places by walking there, firing `locationDiscovered` and `poiDiscovered` in client scripts |
| `levelPeople`                         | `KCDS_SERVER_LEVEL_PEOPLE`         | `false`                                    | the game's own people of the level, with their daily routines, the same for all players; see [The level's people](npcs.md#the-levels-people) |
| `npcHouses`                           | `KCDS_SERVER_NPC_HOUSES`           | `true`                                     | the level's people own houses; `false`: at night they walk out of the map along its roads and come back in the morning; see [Where the people spend the night](npcs.md#where-the-people-spend-the-night) |
| `beehiveHoney`                        | `KCDS_SERVER_BEEHIVE_HONEY`        | `true`                                     | the level's beehives hold 10 honey that grows back; `false`: they hold only what your resources add; see [Beehives](stashes.md#beehives) |
| `horseTownLimit`                      | `KCDS_SERVER_HORSE_TOWN_LIMIT`     | `true`                                     | ridden horses only trot in towns, as in the game (a spur gets the rider's "speeding" remark); `false`: they keep every gait, the gallop too, everywhere (since 1.2.1) |
| `blockedScripts`                      | `KCDS_SERVER_BLOCKED_SCRIPTS`      | none                                       | the game's own quest scripts that never start in the players' games; see [The game's own scripts](#the-games-own-scripts) |
| `adminPort`, `adminPassword`, `adminBind`, `adminTlsCert`, `adminTlsKey` | `KCDS_ADMIN_*` | off, -, `127.0.0.1`      | [KCDS-Admin](#kcds-admin)                                |
| `restartTimes`                        | `KCDS_RESTART_TIMES`               | none                                       | daily restarts, such as `["06:00", "18:00"]`             |
| `luaCallLimit`                        | `KCDS_LUA_CALL_LIMIT`              | `5`                                        | seconds a call into a server Lua script may run, 1 to 600 ([Lua](/docs/lua)) |
| `vendorShelfLimit`                    | `KCDS_VENDOR_SHELF_LIMIT`          | `128`                                      | most rows of a vendor's shelf and of the items it buys (`Vendor.setShelf`, `setOffers`), 1 to 5000. Above 128 is experimental: the whole shelf goes to the player again after every change (5000 rows is about 500 KB) and the game's shop screen lists every row |
| `voiceMode`, `voiceUrl`, `voiceServerId`, `voiceSecret`, `voicePublicAddress` | `KCDS_SERVER_VOICE_MODE`, `_URL`, `_ID`, `_SECRET`, `_PUBLIC` | `embedded` | voice chat on [a separate voice server](voice.md#a-separate-voice-server) |
| `tickRate`, `interestRadius`, `interestHysteresis`, `maxCharacters`, `snapshotWorkers`, `metrics` | `KCDS_SERVER_TICK_HZ` and others | see [Capacity and tuning](#capacity-and-tuning) |          |

An unknown key, or a value of the wrong type, is reported at startup and ignored. The log line `CONFIG server.json: N settings` says how many the
file set.

### The game's own scripts

The game's own scripts run in every player's game: its quests and side quests, with their triggers, cutscenes
and dialogs. KCDS already hides the game's story cutscenes, but a quest's script still runs where a player
walks into it. Falling into a certain mine shaft in the Kutná Hora region, for example, starts the side quest of that
shaft (`kutnohorsko::tarasMura`) for the player.

`blockedScripts` lists the scripts that never start in a player's game on this server. Each is a folder of the
game's quests, written with `::` or `/` between its parts, and blocks that folder with everything in it:

```json
{
  "blockedScripts": ["kutnohorsko::tarasMura", "kutnohorsko/eventPlaces/ksta_tarasMura1"]
}
```

The folders are those under `Quests/Final/Barbora/` in the game's `Data/Scripts.pak` (a zip file), so
`kutnohorsko::tarasMura` is `Quests/Final/Barbora/kutnohorsko/tarasMura`. The game's own `brambora::Barbora::`
in front is allowed and left out. A path takes letters, digits and `_`, up to 160 characters, and a server takes
up to 64 paths; any other path stops the server with a message. The environment variable takes the paths
separated by commas.

- The server logs `WORLD the game's scripts <path> do not start` for each path, and a player's game logs
  `CAMPAIGN the game's scripts <module> not started` for each script it kept from starting.
- The scripts are kept from starting as the world loads, so a change needs a server restart.
- Block quest folders only. The game's world systems are scripts too (`utils`, `open_world`), and a world
  without them can break.

## The server browser

A server is not listed until you configure a [Server token](#server-token) and turn listing on with `"master": true` in
`server.json` (or `KCDS_MASTER_URL=on`; `"master": "on"` from before 1.0.4 works too). It then lists itself through
<https://master.kcdsynced.com>, with its name, map, players, version and address. The listing refreshes every 15 seconds and is removed when the
server stops. Without `"master": true`, the server log says `MASTER private, not listed`, and players join by address or a join link
([Private servers and join links](#private-servers-and-join-links)).

```json
{
  "name": "My KCDS server",
  "serverToken": "kcds_srv_...",
  "master": true
}
```

| Variable                     | Meaning                                                                                           |
| ---------------------------- | ------------------------------------------------------------------------------------------------- |
| `KCDS_SERVER_NAME`           | the name players see, up to 64 characters                                                         |
| `KCDS_SERVER_PUBLIC_ADDRESS` | the `host:port` players dial. Without it, the listing uses your public IP and the server's port. Needed behind a proxy or for a DNS name |
| `KCDS_SERVER_IMAGE_URL`      | optional `https://` address of your card picture; it also shows while a player connects, from the list or by your listed address or join link |
| `KCDS_SERVER_DESCRIPTION`    | optional short description, up to about 300 characters, shown when a player opens your server's row |
| `KCDS_SERVER_TAGS`           | optional tags, comma separated, from the fixed list below; at most 8                              |
| `KCDS_SERVER_WEBSITE`        | optional `http://` or `https://` address; the browser shows an **Open website** button that opens it in the player's own web browser |
| `KCDS_MASTER_URL`            | `on` lists the server on the official KCDS Master; `off` or unset keeps it unlisted (release builds always authenticate with the official Master) |

A server running in [localhost development mode](#localhost-development-mode) (without a token) cannot appear on the
server list. Each of these settings can also be set in `server.json`.

Tags come from a fixed list kept on the master, so players' tag filters are the same on every server: `Roleplay`, `PvP`, `PvE`,
`Hardcore`, `Whitelist`, `Events`, `Racing`, `Siege`, `Survival`, `Freeroam`, `Economy`, `Beginner-friendly`, `Voice chat` and
`18+`. Their case does not matter. A tag that is not on the list is reported at startup and left out.

## KCDS-Admin

Each server has a built-in admin page for your browser. It stays off until you set both the port and the password:

| Variable                                    | Meaning                                                                                                     |
| ------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `KCDS_ADMIN_PORT`                           | the TCP port, such as `30121`                                                                               |
| `KCDS_ADMIN_PASSWORD`                       | the owner's password, at least 8 characters; you sign in as `owner`                                         |
| `KCDS_ADMIN_BIND`                           | optional interface; `127.0.0.1`, only this computer, by default; `0.0.0.0` for all                          |
| `KCDS_ADMIN_TLS_CERT`, `KCDS_ADMIN_TLS_KEY` | optional PEM certificate and key files, to serve over HTTPS                                                 |

If the page can be reached from the internet, use HTTPS, or a reverse proxy with it.

Open `http://127.0.0.1:30121/` and sign in.

### Tabs

**Status:** players, level, version, uptime, password and join link.

**Players:** everyone online, with ping and identifiers. You can message, teleport, kick or ban them. A ban covers all identifiers except the address,
for a set time or permanently.

**Bans:** this server's bans, from `bans.json` in the resources folder. Add one by identifiers such as `steam:7656...` or `hardware:...`, or lift one. A
banned player is told the reason and end time.

**Console:** the live log. The owner can also run console commands, such as `restart my-gamemode` or your resources' own.

**Resources** (owner): start, stop or restart each one.

**Accounts** (owner): add moderators. A moderator can see everything and act on players and bans, but cannot run commands or change resources or accounts.
Passwords are stored only as a scrypt hash in `admin-accounts.json`.

**Settings** (owner) has several parts:

- **Editor:** change `server.json`, then save, or save and restart in a minute. It must be one JSON object, and it applies at the next start.
- **Where the server listens:** sets the game's port and interface (`port`, `bind`), the admin's port and interface (`adminPort`, `adminBind`), and the status API's
  port (`httpPort`). A change is written into the editor, ready to save. After changing the admin's port or address, the page answers there once the server has
  restarted, so open it and sign in again. A command-line option or environment variable with the same setting wins over `server.json`.
- **Backups:** copies the resources folder with its data, `server.json` and the bans to `backups/<date-time>/` next to the resources folder, either now or before each
  planned stop or restart. It leaves out `node_modules` and files over 64 MiB, and keeps the newest 10.
- **Crash reports:** a run that ended abnormally, through a crash or killed process, is written to `crashes/<date-time>.json` next to the resources folder, with its last
  200 log lines. Each opens from the list, and the newest 20 are kept.
- **Updates:** checks the KCDS update feed and installs a newer server with one click. Changed files (the server, `runtime/`, `README.txt`) are downloaded and checked
  against the release's signature, and the server restarts a minute later, with players warned. `server.json`, resources and the start script are never changed.
  `KCDS_UPDATE_CHANNEL=preview` follows preview releases. This is for the Linux server package; it is off in Docker, where you pull the new image.

### Sign-in and sessions

Five wrong passwords from one address lock it out for 5 minutes. The sign-in page shows the tries left and when it unlocks. A session lasts 12 hours, and the header shows
until when.

A planned restart or stop appears as a banner with a countdown on all screens, including for moderators, but only the owner can cancel it. The page also works on a phone,
where the sections fold into one menu. All admin actions go to the server log with the account that did them.

### The admin API

The page uses a JSON API on the same port, which you can also script, for a Discord bot or cron job for example. Sign in once and send the session cookie with each
request. A request that changes something (POST, PUT, DELETE) must have the header `X-KCDS-Admin: 1`, which pages from other sites cannot add. The body is JSON of up to 64
KiB.

```sh
curl -c admin.txt -H "X-KCDS-Admin: 1" -H "content-type: application/json"   -d '{"name":"owner","password":"..."}' http://127.0.0.1:30121/api/login
curl -b admin.txt http://127.0.0.1:30121/api/players
curl -b admin.txt -H "X-KCDS-Admin: 1" -H "content-type: application/json"   -d '{"text":"Server restarts at 20:00"}' http://127.0.0.1:30121/api/players/1/message
```

| Route                                                  | Who       | Body                             | Answer                                                                          |
| ------------------------------------------------------ | --------- | -------------------------------- | ------------------------------------------------------------------------------- |
| `POST /api/login`                                      | anyone    | `{name, password}`               | the session, as `GET /api/session`, and the `kcds_admin` cookie (HttpOnly, SameSite=Strict, 12 hours) |
| `POST /api/logout`                                     | signed in |                                  | `{ok: true}`                                                                    |
| `GET /api/session`                                     | signed in |                                  | `{name, role, expires, listen}`; `role` is `owner` or `moderator`, and `listen` is where the admin answers, `{scheme, bind, port}` |
| `GET /api/status`                                      | signed in |                                  | the [status API](#status-api)'s `info.json`                                     |
| `GET /api/players`                                     | signed in |                                  | `[{id, name, ping, ip, identifiers, position}]`                                 |
| `POST /api/players/{id}/message`                       | signed in | `{text}`                         | `{ok: true}`; a chat line from "Admin"                                          |
| `POST /api/players/{id}/teleport`                      | signed in | `{x, y, z}`                      | `{ok: true}`                                                                    |
| `POST /api/players/{id}/kick`                          | signed in | `{reason}`                       | `{ok: true}`; the reason, by default "Kicked by an admin.", is cut to 200 bytes |
| `POST /api/players/{id}/ban`                           | signed in | `{reason, minutes}`              | `{ok: true}`; bans all identifiers except the address, which could hit strangers behind a shared router, and kicks them with the ban's text; `minutes: 0` is permanent |
| `GET /api/bans`                                        | signed in |                                  | `[{id, identifiers, reason, by, at, until, active}]`                            |
| `POST /api/bans`                                       | signed in | `{identifiers, reason, minutes}` | `{ok: true}`; 1 to 8 identifiers such as `steam:7656...`                        |
| `DELETE /api/bans/{id}`                                | signed in |                                  | `{ok: true}`                                                                    |
| `GET /api/log?after=N`                                 | signed in |                                  | `{lines: [{seq, time, source, text}]}`, the lines after `seq` N                 |
| `POST /api/command`                                    | owner     | `{text}`                         | `{ok: true}`; runs a [console command](#console-commands)                       |
| `GET /api/resources`                                   | owner     |                                  | `[{name, version, running}]`                                                    |
| `POST /api/resources/{name}/start` (`stop`, `restart`) | owner     |                                  | `{ok: true}`                                                                    |
| `GET /api/config`                                      | owner     |                                  | `{path, text, exists}`, with `server.json` as text                              |
| `PUT /api/config`                                      | owner     | `{text}`                         | `{ok: true}`; refused unless the text is one JSON object                        |
| `GET /api/backups`, `POST /api/backups`                | owner     |                                  | the backups; a new one gives `{name, bytes, skipped}`                           |
| `GET /api/crashes`, `GET /api/crashes/{name}`          | owner     |                                  | `[{name, kind, startedAt, endedAt}]`; one report with its last log lines        |
| `GET /api/updates`                                     | owner     |                                  | `{available, reason, current, channel, staged}`                                 |
| `POST /api/updates/check`                              | owner     |                                  | `{release, sequence, newer}`                                                    |
| `POST /api/updates/install`                            | owner     | `{minutes}`                      | downloads the release, then restarts into it in `minutes`                       |
| `GET /api/server`                                      | signed in |                                  | `{pending}`: the planned stop or restart, or `null`                             |
| `POST /api/server/restart` (`stop`)                    | owner     | `{minutes}`                      | `{pending: {restart, at, by, daily}}`                                           |
| `POST /api/server/cancel`                              | owner     |                                  | `{ok: true}`                                                                    |
| `GET /api/accounts`, `POST /api/accounts`              | owner     | `{name, password}`               | `[{name, role}]`; `{ok: true}`                                                  |
| `DELETE /api/accounts/{name}`                          | owner     |                                  | `{ok: true}`; their sessions end at once                                        |

### Example answers

Times in `at`, `until`, `time` and `expires` are milliseconds since 1970.

`POST /api/login {"name": "owner", "password": "..."}`, and `GET /api/session`:

```json
{
  "name": "owner",
  "role": "owner",
  "expires": 1793068145011,
  "listen": { "scheme": "http", "bind": "127.0.0.1", "port": 30121 }
}
```

A wrong password:

```json
{ "error": "wrong name or password", "triesLeft": 1 }
```

The sixth try from one address within 5 minutes, also with the header `Retry-After: 141`, the seconds until it unlocks:

```json
{ "error": "too many failed sign-ins; wait 5 minutes", "retryAfter": 141 }
```

`GET /api/players`:

```json
[
  {
    "id": 1,
    "name": "Henry",
    "ping": 42,
    "ip": "203.0.113.7",
    "identifiers": [
      { "kind": "steam", "id": "76561198000000001", "verified": true },
      { "kind": "hardware", "id": "3f2a3f2a...", "verified": false },
      { "kind": "ip", "id": "203.0.113.7", "verified": true }
    ],
    "position": { "x": 1234.5, "y": 820.25, "z": 31 }
  }
]
```

`GET /api/bans`, after `POST /api/players/1/ban {"reason": "Cheating", "minutes": 60}`:

```json
[
  {
    "id": "2ad9433eed394c0c",
    "identifiers": ["steam:76561198000000001", "hardware:3f2a3f2a..."],
    "reason": "Cheating",
    "by": "owner",
    "at": 1793010558544,
    "until": 1793014158544,
    "active": true
  }
]
```

`GET /api/log?after=4`:

```json
{
  "lines": [
    {
      "seq": 5,
      "time": 1793010492309,
      "source": "host",
      "text": "KCDS-Admin: owner signed in (owner) from 127.0.0.1"
    },
    {
      "seq": 6,
      "time": 1793010492314,
      "source": "host",
      "text": "KCDS-Admin: owner messages Henry (1): Server restarts at 20:00"
    }
  ]
}
```

`GET /api/resources`:

```json
[{ "name": "my-gamemode", "version": "1.2.0", "running": true }]
```

`POST /api/backups`:

```json
{ "name": "20261026-102812", "bytes": 360, "skipped": [] }
```

`GET /api/updates`, on a server not started from a KCDS server package:

```json
{
  "available": false,
  "reason": "this server does not run from a KCDS server package",
  "current": "",
  "channel": "server-linux-stable",
  "staged": null
}
```

`POST /api/server/restart {"minutes": 5}`:

```json
{ "pending": { "restart": true, "at": 1793010792348, "by": "owner", "daily": false } }
```

### Refusals

A refused request gets an HTTP status with `{error}`:

| Status | `error`                                                                                                                       |
| ------ | ----------------------------------------------------------------------------------------------------------------------------- |
| 400    | the request's fault, such as `not valid JSON: ...` (a `PUT /api/config`), `a message of 1 to 512 bytes`, `a position x, y, z in the world`, `A password of 8 to 128 bytes`, `A ban needs 1 to 8 identifiers, a reason and its length in minutes` |
| 401    | `sign in first`; at sign-in, `wrong name or password` with `triesLeft`                                                        |
| 403    | `missing X-KCDS-Admin header`; `only the owner may do this` for a moderator                                                   |
| 404    | `no such player`, `no such ban`, `not found`                                                                                  |
| 429    | `too many failed sign-ins; wait 5 minutes` after 5 failures from one address in 5 minutes, with `retryAfter` and the header `Retry-After` in seconds |

### Restarts

The owner can restart or stop the server from the Status tab, immediately or in 1, 5 or 15 minutes. `KCDS_RESTART_TIMES=06:00,18:00` restarts it daily at those times,
by the server computer's clock.

Players are told in chat 15, 5 and 1 minute before, and 10 seconds before. A planned restart can be cancelled.

A restart ends with exit code 75, and `start-server.sh` and the Docker image then start the server again. Any other exit, or a stop signal, stops it
for good.

## Private servers and join links

A private (unlisted) server is one the browser does not list: any server whose `master` is `false` (the default). Players join by
address through Direct connect, or by a join link.

Any non-localhost private server still requires a [Server token](#server-token) and authenticates with KCDS Master to
obtain a signed server lease, admit only legally owned games, and enforce global bans. It also counts toward the players
online on kcdsynced.com while staying hidden from the public server browser. A server started without a token runs only
in [localhost development mode](#localhost-development-mode) on `127.0.0.1` / `::1`, sends nothing to Master, and accepts
only local connections.

Players can also keep it in their Favourites: **ADD BY IP / DNS** on the Favourites list, or the star beside Direct connect.
It then shows like a listed server, marked "by address", with the name, players and ping the game asks the server itself
for (`/kcds/info.json` on the game port, over TCP, the same answer as the [status API](#status-api)'s `info.json`). Only
that player sees it. The server needs the TCP game port open, as it does for fast resource downloads.

A join link opens KCDS and joins from the browser, so the password prompt and refusals appear there as usual:

| Link                                | Joins                                                                                             |
| ----------------------------------- | ------------------------------------------------------------------------------------------------- |
| `kcds://join/play.example.com:7777` | that address, listed or not                                                                       |
| `kcds://server/<id>`                | the listed server with that id; the server log shows `join link kcds://server/<id>` once listed, and `info.json` has it as `joinLink` |

Put a link on your website or Discord: `<a href="kcds://join/play.example.com:7777">`. The launcher registers `kcds://` links for the player's Windows account at each start,
so they work once KCDS has run once. A link only names a server and possibly its version. It never carries a password or other setting.

### Staying on an older release

A link can name the KCDS version your server runs: `kcds://join/play.example.com:7777?version=0.3.4.1`. The launcher then starts that version, installing it from the update
feed if needed, so a server on an older release can still be joined after a new one comes out. The next start without a version returns to the newest.

Every release from 0.3.4.1 on is in the feed. For any other version, the player is told the name, and no client starts. Other launchers can do the same with
`kcds-launcher.exe --connect play.example.com:7777 --version 0.3.4.1`. With `--join-token <text>` the server's resources also get a text
from that launcher as `request.joinToken` ([How players connect](players-connecting.md#a-token-from-your-own-launcher)).

## Global platform bans and server verification

KCDS enforces platform-wide player and server bans across every non-localhost server (listed and unlisted). Server
owners do not need to configure anything for this gate beyond setting their [Server token](#server-token).

- **Mutual server verification:** On startup (and every 5 minutes after), the server authenticates to KCDS Master
  using its `serverToken`, a persistent Ed25519 key (`server-identity.key`), and a salted fingerprint of the host
  machine to obtain a short-lived signed lease (15-minute lifetime). Official KCDS clients verify that lease during
  the handshake before joining any non-localhost address, and Master re-checks the server and token status on every
  player join.
- **Global player bans:** Master checks each joining player's store account, linked Discord account, multi-component
  hardware fingerprint, and IP/CIDR before issuing a signed licence pass bound to your server's key and connection.
  The native `kcd2s-server` binary verifies that pass before any resource script or `playerConnecting` hook runs, so
  no resource or configuration edit can bypass it. If a player is globally banned while already online on your server,
  the server picks up the revocation from Master and automatically evicts them within about 15 seconds.
- **Global server, machine and operator bans:** KCDS can globally ban abusive servers, host machines, IPs/CIDRs,
  tokens or operators. A banned server or revoked token loses its lease immediately, kicks connected players, refuses
  new connections and shuts down; official clients refuse any non-localhost server without a valid lease, even if it
  is unlisted or regenerates its key.
- **Your local policies still apply:** Server-local controls — `requireDiscord` ([Verified Discord
  accounts](#verified-discord-accounts)), store allowlists and `familySharing` in `licence.json` ([A legal copy of the
  game](licence.md#for-server-owners)), server passwords, whitelists, local `bans.json` (and KCDS-Admin bans), and
  your `playerConnecting` scripts — continue to work on top of the global platform gate.

See [Central bans](licence.md#central-bans) for details on what Master checks and stores.

## Verified Discord accounts

`"requireDiscord": true` (`KCDS_REQUIRE_DISCORD=on`) admits only players who verified their Discord account. A player who has not
sees "The gatekeeper asks for your Discord" with **VERIFY DISCORD**. The Discord app asks them to allow KCDS, or their browser does when
the app is not running or they close its window; once they allow it, the game joins again by itself. Players verify once: every server that asks for it lets them in from then on.

The check comes after the password and the server's bans, before the whitelist and your `playerConnecting` handlers. Off, nobody is
asked to verify anything, and `discordVerified` tells your resources who did ([Identifying a player](licence.md#a-verified-discord-id)).

## Password

`KCDS_SERVER_PASSWORD`, 1 to 64 characters, admits only players who type it. The browser marks the server PASSWORD and asks before the first try. A player joining by address
without it, or with a wrong one, sees "The gate is locked" with a password field, and joins once they enter the right one.

Under the field, **Remember password** keeps it for that server (by its listing, or by the address joined), and the next join uses
it without asking. The game keeps remembered passwords on the player's PC, encrypted for their Windows account. When you change the
password, a player whose remembered one is refused is told so and asked for the new one as usual; the old one is forgotten.

The password is checked before the whitelist and before your `playerConnecting` handlers, and `info.json` says `"password": true`.

**How it is protected:** the game sends a SHA-256 proof made with the server's one-time handshake number, not the password, so a proof works for only that connection. The
password is never written to the log or passed to your resources' events. An invalid value, too long or with control characters, lets nobody in and says so in the log, so the
server is not left open.

## Status API

With `KCDS_HTTP_PORT` set, which is also the port of your resources' routes (see [Http](/docs/api/http)), the server answers three read-only JSON addresses, for your website,
a Discord bot or a server list. `KCDS_HTTP_BIND` picks the interface, by default all of them.

| Address             | Answer                                                                                                     |
| ------------------- | ---------------------------------------------------------------------------------------------------------- |
| `GET /info.json`    | `name`, `image`, `level`, `players`, `maxPlayers`, `version`, `protocol`, `password` (whether joining asks for one), `playerList` (whether `/players.json` is public), `licence` (`stores` and `familySharing`), `resources` (those running), `joinLink` (`""` while unlisted), `uptime` (seconds) |
| `GET /dynamic.json` | `name`, `level`, `players`, `maxPlayers`: what changes, for polling                                        |
| `GET /players.json` | the scoreboard, `[{ "id": 3, "name": "Hans" }, ...]`; `KCDS_PUBLIC_PLAYER_LIST=off` makes it private (403) |

`info.json` is also always answered on the game port over TCP, at `/kcds/info.json`, without `KCDS_HTTP_PORT`: the server browser
asks it there for a player's favourites by address.

```text
> curl http://my-server:30120/dynamic.json
{"name":"Rattay Roleplay","level":"trosecko","players":12,"maxPlayers":64}
```

`info.json` for a server with two players:

```json
{
  "name": "Rattay Roleplay",
  "level": "trosecko",
  "players": 2,
  "maxPlayers": 64,
  "image": "https://example.com/card.png",
  "version": "0.3.2",
  "protocol": 2,
  "password": false,
  "playerList": true,
  "licence": { "stores": ["steam", "gog", "epic", "xbox"], "familySharing": true },
  "resources": ["my-gamemode"],
  "joinLink": "kcds://server/6180b06a1f1bdefb",
  "uptime": 5400
}
```

No answer contains anything secret, such as a password, a player's address or identifier, or any other setting. Any website can read them
(`Access-Control-Allow-Origin: *`). Answers are never cached, and one address can ask at most 20 times per second.

## Capacity and tuning

All of these are optional. An invalid value is reported at startup and ignored.

| Variable                          | Default                              | Meaning                                                                                   |
| --------------------------------- | ------------------------------------ | ----------------------------------------------------------------------------------------- |
| `KCDS_SERVER_MAX_PEERS`           | 32                                   | most players at once, 1 to 1024; others are refused as "server full"                      |
| `KCDS_SERVER_TICK_HZ`             | 60                                   | the server's tick rate, 10 to 240                                                         |
| `KCDS_SERVER_INTEREST_RADIUS`     | 150                                  | metres within which a player receives other players and entities                          |
| `KCDS_SERVER_INTEREST_HYSTERESIS` | 25                                   | extra metres before something leaves a player's view                                      |
| `KCDS_SERVER_MAX_CHARACTERS`      | 0                                    | per-player budget for players, NPCs and horses, including their own character; 0 turns it off, otherwise 1 to 4096 |
| `KCDS_SERVER_SNAPSHOT_WORKERS`    | CPU threads minus one (2 to 16)      | threads building world updates; 0 or 1 uses one thread                                    |
| `KCDS_SERVER_METRICS`             | off                                  | prints server metrics at this interval in seconds                                         |

### The character budget

`maxCharacters` in `server.json` sets the same budget. It changes which characters a player receives, not how many people can connect. It is opt-in, because no value has been
measured as safe for every area, outfit, hardware setup and mix of players, NPCs and horses. A larger number does not mean that many visible characters are supported. The
level's own population comes on top of it.

**Who is chosen:** a player's own character always stays. Current combat opponents, owned characters and characters simulated by that client come first, and the rest go by
distance. Characters already visible get the `interestHysteresis` distance as an advantage, which reduces changes near the boundary. A mounted player and their horse compete
together when both are in view. A budget of 1 leaves room only for the local player. Dimension and private visibility rules still apply, including to owned characters.

**Who is left out:** characters beyond the budget remain on the server and return with current state when selected again. NPCs and horses with no eligible client to simulate them
stay at their last reported state.

**Departures:** a departing character keeps its slot until the client confirms removal, so under packet loss, fewer characters can briefly be visible.

**Measuring:** with `KCDS_SERVER_METRICS` on, the `KCDS_METRICS_CONFIG` line records `max_characters`, and each `KCDS_METRICS` line has `characters`: `candidates`, `admitted`,
`resident`, `retiring` and `deferred`. These are totals across clients, so a character seen by two players counts twice. `resident` counts reserved slots, including removals
awaiting confirmation, and is not a count of loaded models. `deferred` shows characters held back by the budget, separately from bandwidth deferrals. Measure a typical busy area
before choosing a budget for production.

### Idle players

An unchanged, verified idle player sends a complete owner report every 100 ms. The server shares its idle clock and animation progress every second. Advancing playback in the same
idle animation does not cause extra reports, and refreshes include the current progress.

Movement, turning, animations starting or stopping, other state changes and authority changes skip this interval. Combat, riding, aiming and incomplete activity reports do not
qualify as idle. Complete refreshes still recover lost reports, and transport acknowledgements and connection liveness continue independently.

### Update cache metrics

The `snapshots` metrics include `update_cache_hits`, `update_cache_misses` and `update_cache_fallbacks`, counting update encodings that were reused, newly cached or handled without
the cache during the interval. To get the reuse rate, divide hits by the sum of the three. Fallbacks do not discard updates or change delivery rules.

`update_cache_busy_fallbacks`, `update_cache_variant_fallbacks`, `update_cache_memory_fallbacks` and `update_cache_phase_fallbacks` separate concurrent work, cache entry limits,
memory limits and an unavailable cache phase. They add up to `update_cache_fallbacks`, and a high rate helps explain reduced reuse.

Snapshot entries of equal priority keep a stable order across worker counts, so changing `snapshotWorkers` does not change visibility, ownership or acknowledgement requirements.

### Snapshot bandwidth

Bandwidth limits defer entries that do not fit. After enough credit or waiting time, the highest-priority entry can exceed the limit as the only optional entry in that snapshot, so
smaller updates cannot hold up a large new character forever. Later snapshots account for the extra.

`snapshots.deferred_constructs` counts deferred attempts, including repeats for one character, and not distinct missing characters. When measuring a crowded scene, check delivered
character counts as well.

## Console commands

| Command                                   | Effect                                                                                     |
| ----------------------------------------- | ------------------------------------------------------------------------------------------ |
| `start <resource>`                        | starts a resource                                                                          |
| `stop <resource>`                         | stops a resource and those depending on it                                                 |
| `restart <resource>`, `ensure <resource>` | restarts a resource and its running dependents; players switch client parts without restarting the game |
| `refresh`                                 | finds new and changed manifests, but starts nothing new                                    |
| `refreshall`                              | stops all resources, reads the manifests again, and restarts those that were running       |

Any other command reaches your resources as the `consoleCommand` event; see [Timers, logging and the runtime](timers.md).

## Resources

Each folder in `resources/` whose `package.json` has a `"kcds"` section starts with the server.
<!-- only examples -->
Two examples come with it:

- `resources/freeroam`: greetings, `/help`, `/players`, `/tp`, `/horse`, appearance commands, the character creator, and NoClip on F3
- `resources/dice`: two players at a dice table get a key hint to start a match
<!-- end -->

Change them or add your own; see [Resources](resources.md).

> **Run only resources you trust.** The resource host runs them with the server's rights.

The resource command inbox keeps messages in order, and holds up to 16,384 messages or 16 MiB of encoded payload, which handles join bursts without silently losing spawn or other
commands. If either limit is exceeded, the server reports `RESOURCE IPC inbox capacity exceeded` and exits with an error. Treat that run as failed, and look for excessive resource
output before restarting. The limits bound the queued payload, not the server's total memory use.

## Optional server files

- `resources/item-config.json` changes the game's items on your server: weight, price, the most units a player can hold, and stats. See [Items](/docs/api/items).
- `resources/level-items.json` with `{ "enabled": true }` starts the server with the level's own items, such as tankards, tools and shop goods, shown for all players to pick up; they are
  off by default. Scripts can switch this with `kcds.world.World.setLevelItemsEnabled`.
- World exports, `<name>.world.json`, spawn props, effects, level edits, areas and patrol routes at startup. List them in `KCDS_WORLD_RESOURCES`; see
  [WorldResource](/docs/api/worldresource).
