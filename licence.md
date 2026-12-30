# A legal copy of the game

To join any KCDS server, a player needs a legally owned copy of Kingdom Come: Deliverance II. This applies
to public and private servers, LAN servers, and a server on the player's own machine.

## How it works

There is no extra sign-in or browser window for players.

1. When a player joins a non-localhost server, the server proves it holds a valid Master-signed lease (issued against
   its [Server token](server.md#server-token), persistent key and host machine), and the player's game verifies that
   lease during the handshake.
2. Their game asks its store for proof of the licence and sends it to KCDS Master together with the server's key.
3. KCDS Master checks the store proof, global player bans and the server's live status, then gives the game a
   short-lived pass bound to that server and connection.
4. The native `kcd2s-server` binary verifies the pass before any resource script runs and before letting the player in.

The game server never sees a password or store token, only the store and account id from the pass.

## Stores

| Store                            | Check      | Status                                                                                       |
| -------------------------------- | ---------- | -------------------------------------------------------------------------------------------- |
| Steam                            | verified   | works and is tested in the game; Steam signs an ownership ticket and Master checks the signature |
| Epic Games Store                 | verified   | full 1.5.6 support alongside Steam (PvP combat, server perks and table patches, custom maps, renderer release guard); Epic signs an ownership token and Master checks it |
| Microsoft Store / Xbox app on PC | verified   | the game checks its licence with the player's Xbox account; the launcher starts it since 1.0.8.1 |
| GOG                              | detected   | the game reports its install and Master judges the report                                    |

**Verified** means Master checked a proof the store signed. **Detected** means the player's own game reported a
legitimate install: GOG copies are DRM-free and GOG gives no proof Master can check, so the game reports the
fingerprints of its files, who signed GOG's own library in it, and whether known crack or emulator files sit
beside the game. Master decides from that report and refuses a copy with crack files or a modified GOG library.
A detected check is weaker than a verified one: a changed game client could report a clean install. Passes say
which check a player passed.

If a copy can't be verified or detected, the player is refused on all servers. Local files, play history and
earlier confirmations don't count otherwise. The server browser explains why ("This copy cannot be verified"):
no supported store, the store is offline or signed out, or it says the account does not own the game.

## Finding and starting the game

The KCDS launcher finds Kingdom Come: Deliverance II by itself: the copy you picked before, then the Steam
libraries, then the Epic Games launcher's installs, then GOG's (with or without GOG Galaxy). If it finds none,
it asks you to pick `KingdomCome.exe`.

Each store's copy starts the way its store expects:

- **Steam** and **GOG** copies start directly.
- An **Epic Games Store** copy starts through the Epic Games launcher, which signs the game in. Keep the Epic
  Games launcher installed and signed in.
- A **Microsoft Store / Xbox app / PC Game Pass** copy starts through Windows, as the Xbox app starts it, and
  the launcher loads KCDS into it (since 1.0.8.1; 1.0.8 refused such a copy). Keep the Xbox app installed and
  signed in: the game checks its licence with your Xbox account.

If the game closes right after it starts, the launcher says that KCDS was not loaded. A game window that opens
anyway is the game without KCDS: close it and start again from the launcher.

## Do you support pirated copies?

No. A copy that can't be verified or detected can't join any KCDS server, listed or private, and no server
setting changes that.

## For server owners

**Always on, verified in the native binary.** Every server requires a valid Master-signed pass, whether listed on
Master or not, including on localhost. The native `kcd2s-server` binary checks the pass against Master's pinned public
keys before any resource script or `playerConnecting` hook runs. No setting turns this off, and a `"required"` key in
`licence.json` is not read.

**Mutual server verification.** Every non-localhost server (listed and unlisted) needs a free
[Server token](server.md#server-token) from <https://kcdsynced.com/host> to obtain a signed server lease from Master.
Official clients refuse any non-localhost server without a valid lease; servers without a token run only in
[localhost development mode](server.md#localhost-development-mode) on `127.0.0.1` / `::1`.

**Passes are tied to a server.** Each pass is bound to the server's Ed25519 public key and the player's connection
handshake. A pass made for another server is refused, so passes cannot be passed along.

**Your own rules still apply on top.** `licence.json` in the resources folder can narrow what your server accepts on
top of KCDS's global gate:

- `"stores": ["steam", "epic", "xbox"]`
- `"familySharing": false` refuses shared copies. The Microsoft Store proof cannot tell a shared copy apart, so
  that proof is then refused.

`requireDiscord` ([Verified Discord accounts](server.md#verified-discord-accounts)), server passwords, whitelists,
local `bans.json` bans and `playerConnecting` handlers all continue to work alongside `licence.json`.

**No store keys needed.** The server checks passes with Master's pinned public keys, so it needs no store or publisher
key.

## Identifying a player

On the server, each `player` and each `request` in `playerConnecting` has these fields:

| Field          | Comes from                                                                    | Verified                  |
| -------------- | ----------------------------------------------------------------------------- | ------------------------- |
| `steamId`      | the pass, when the store is Steam                                             | yes                       |
| `store`        | the pass: `steam`, `epic`, `xbox` or `gog`                                    | yes                       |
| `storeAccount` | the pass: the account id in that store                                        | yes                       |
| `discordId`    | the pass once the player linked their Discord account, else their Discord app | when `discordVerified`    |
| `deviceId`     | a SHA-256 of the Windows installation id and board's UUID                     | no, the client reports it |

Since every player has a pass, `steamId`, `store` and `storeAccount` are set on every server, including
whitelisted and private ones. A Steam id the client reports itself is never treated as verified.

`player.identifiers` and `request.identifiers` give all of these as a list of `{ kind, id, verified }`:

- the store account, as `steam`, `epic`, `xbox` or `gog` (verified)
- `discord` (verified once linked, else reported) and `hardware` (reported)
- `ip` (verified)

`player.getIdentifier('steam')` returns one, or `''`.

Base your own bans on a verified kind, because a changed client can report any device id, and any
Discord id that is not linked.

### A verified Discord id

KCDS never asks a player about Discord on its own. A server with `requireDiscord` on
([Verified Discord accounts](server.md#verified-discord-accounts)) turns away players who have not
verified their Discord account, and their game offers **VERIFY DISCORD**: the Discord app asks
them to allow KCDS (their browser does when the app is not running or they close its window), and
the KCDS Master checks the answer with Discord and keeps the Discord account with their store
account. The game then joins again.

From then on their pass carries it on every server: `discordId` is that account,
`discordVerified` is `true` and the `discord` identifier is verified, also when Discord is not
running. Signed in to another Discord account, the pass leaves it out until they verify that one.
A server that does not ask for it still sees who verified:

```js
kcds.core.Events.on('playerConnecting', (request) => {
  if (request.discordVerified) {
    console.info(`${request.nickname} is Discord user ${request.discordId}`);
  }
});
```

```ts
kcds.core.Events.on('playerConnecting', (request) => {
  if (request.discordVerified) {
    console.info(`${request.nickname} is Discord user ${request.discordId}`);
  }
});
```

```lua
kcds.core.Events.on("playerConnecting", function(request)
  if request.discordVerified then
    print(request.nickname .. " is Discord user " .. request.discordId)
  end
end)
```

```cs
Events.On("playerConnecting", (JsValue request) =>
{
    if (request["discordVerified"].AsBool())
    {
        Log.Info($"{request["nickname"]} is Discord user {request["discordId"]}");
    }
});
```

```js
kcds.core.Events.on('playerConnecting', (request) => {
  if (myBans.has(`steam:${request.getIdentifier('steam')}`)) {
    request.reject('You are banned from this server.');
  }
});
```

```ts
kcds.core.Events.on('playerConnecting', (request) => {
  if (myBans.has(`steam:${request.getIdentifier('steam')}`)) {
    request.reject('You are banned from this server.');
  }
});
```

```lua
kcds.core.Events.on("playerConnecting", function(request)
  if myBans["steam:" .. request:getIdentifier("steam")] then
    request:reject("You are banned from this server.")
  end
end)
```

```cs
Events.On("playerConnecting", (JsValue request) =>
{
    if (myBans.Contains($"steam:{request.Call("getIdentifier", "steam")}"))
    {
        request.Call("reject", "You are banned from this server.");
    }
});
```

## DLCs

A Steam licence lists the Kingdom Come: Deliverance II DLCs the account owns, and Master puts them in the pass
under Steam's signature. A resource reads them, and no script can grant one:

| Name                  | Steam app | The game's DLC list                                          |
| --------------------- | --------- | ------------------------------------------------------------ |
| `quest_for_valor`     | 3118100   | QuestForValor                                                |
| `huntsman`            | 3118110   | GoldEditionHuntsman                                          |
| `season_pass_shields` | 3118120   | SeasonPassShields                                            |
| `bandit_camps`        | 3368600   | BanditCamps                                                  |
| `forge_tycoon`        | 3368610   | ForgeTycoon                                                  |
| `mysteria_ecclesiae`  | 3368620   | MysteriaEcclesiae, with the Sedlec monastery map `klaster`   |

```js
kcds.core.Events.on('playerConnect', (player) => {
  if (!player.hasEntitlement('kcd2_dlc:forge_tycoon')) {
    console.info(`${player.nickname} has no Forge Tycoon: the forge quest stays closed`);
  }
});
```

```ts
kcds.core.Events.on('playerConnect', (player) => {
  if (!player.hasEntitlement('kcd2_dlc:forge_tycoon')) {
    console.info(`${player.nickname} has no Forge Tycoon: the forge quest stays closed`);
  }
});
```

```lua
kcds.core.Events.on("playerConnect", function(player)
  if not player:hasEntitlement("kcd2_dlc:forge_tycoon") then
    print(player.nickname .. " has no Forge Tycoon: the forge quest stays closed")
  end
end)
```

```cs
Events.On("playerConnect", (Player player) =>
{
    if (!player.HasEntitlement("kcd2_dlc:forge_tycoon"))
    {
        Log.Info($"{player.Nickname} has no Forge Tycoon: the forge quest stays closed");
    }
});
```

`player.entitlements` gives all of them as `{ kcd2Dlc: [names] }`, and so does `request.entitlements` in
`playerConnecting`. Epic, Microsoft Store and GOG passes list no DLCs yet, so a resource should give those
players a way around a DLC's content.

The server itself keeps one map for owners: `klaster` belongs to Mysteria Ecclesiae, though its files come with
every copy. `player.setMap('klaster')` returns `false` for a player without the DLC, and a server whose first map
is `klaster` admits only owners. What else a player without a DLC gets is up to your resources.

## Central bans

Besides each server's own bans, KCDS keeps platform-wide bans on Master for cheating and abuse across servers.
Servers need no extra setup for this gate and never have to query bans themselves.

### Global player bans

A globally banned player gets no licence pass, so no KCDS server (listed or unlisted) admits them, and their game
shows the reason and any end date. Because the native `kcd2s-server` binary verifies every pass before scripting hooks
run, global player bans cannot be bypassed by resources or server settings.

- **What a player ban covers:** store accounts (across Steam, Epic, Xbox and GOG), linked Discord accounts,
  salted multi-component hardware fingerprints, and IP addresses/CIDRs. When a banned player tries to evade with a
  fresh account or machine identifier, Master blocks the attempt and links the new identifier to the active ban.
- **Mid-session eviction:** if a player is globally banned while already online, Master includes them in its
  revocation feed and the server automatically kicks them within about 15 seconds.

### Global server, machine and operator bans

Because every non-localhost server authenticates with a [Server token](server.md#server-token), persistent Ed25519
key and salted Linux host-machine fingerprint, KCDS can also globally ban an abusive server, host machine, IP/CIDR,
token or Discord operator across both listed and unlisted servers.

- A banned server or revoked token loses its Master-signed lease immediately, kicks active players, refuses new
  connections and shuts down.
- Master re-checks server and token status on every player join, and official clients cryptographically refuse any
  non-localhost server without a valid lease — even if the server is unlisted or deletes its key.

### Server-local policies

Global bans act as a platform baseline; your own policies still run on top of them. `requireDiscord`, `licence.json`
store allowlists and `familySharing`, server passwords, whitelists, local `bans.json` (and KCDS-Admin bans), and
`playerConnecting` scripts all work as before.

Only the KCDS team issues and lifts global bans, and every ban, lift and revocation goes into an audit log. To appeal,
write to the KCDS team on our Discord with the ban id the game showed you.

## What Master stores

To run global bans and server authorization, Master stores:

| Data                                                              | Purpose                                                                      |
| ----------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| store and account id (such as your SteamID) and linked Discord id | matches player bans to accounts                                              |
| salted SHA-256 hardware component hashes and device ids           | enforces machine bans across all stores; Master never sees raw hardware ids  |
| observed IP addresses, first/last seen times and recent servers   | enforces IP/CIDR bans and links evasion attempts                             |
| operator Discord id, guild membership status and hashed tokens    | verifies [Server tokens](server.md#server-token); raw tokens are never stored |
| server public key, salted host-machine hashes and observed IP     | issues signed server leases and enforces global server/machine bans          |

**How long:** identity records are kept only as long as needed to enforce active bans and detect evasion. You can ask
the KCDS team on Discord to review or delete non-banned identity records. Active bans and audit-log entries are kept
for enforcement and accountability.
