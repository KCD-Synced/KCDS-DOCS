# How players connect

This page follows a player from choosing your server to standing in its world, including what can refuse them and what you can change.

## Reaching the server

| Method             | Details                                                                                         |
| ------------------ | ----------------------------------------------------------------------------------------------- |
| Server browser     | the server lists itself on KCDS Master when it has a [Server token](server.md#server-token) and `master` is `true` in `server.json` (`false` by default; [Running a server](server.md#the-server-browser)) |
| Direct connect     | by address in the browser, such as `play.example.com:7777` or `203.0.113.7:7777`; works for listed and unlisted servers (any non-localhost server still needs a [Server token](server.md#server-token); without one, only `127.0.0.1` / `::1` is accepted) |
| Join link          | `kcds://join/play.example.com:7777`, or `kcds://server/<id>` for a listed one, on your website or Discord ([Private servers and join links](server.md#private-servers-and-join-links)) |
| Launcher           | `serverAddress` in the player's `kcds-launcher.json` joins one server directly ([Getting started](getting-started.md)) |
| Your own launcher  | `kcds-launcher.exe --connect play.example.com:7777 --join-token <text>` joins directly and hands the server a text, such as a one-time ticket ([below](#a-token-from-your-own-launcher)) |

The server listens on one UDP port, 7777 by default. For players outside your network, it must be open in the firewall and forwarded on the
router.

## Checks on the way in

Any of these can refuse a player, and the server browser tells them why. The password comes before the whitelist, and both before your
`playerConnecting` handlers.

1. **KCDS version.** It must match the server's. Whichever way they joined, a player on another version is told which one the server runs, such
   as "This server runs KCDS 0.3.4.1. Your KCDS is another version: join with KCDS 0.3.4.1." Since 1.2.0, when the server runs 1.2.0 or newer,
   the dialog offers **Switch to <version>**: the game keeps running, the launcher downloads that version (only the files that differ from the
   player's, verified like an update) into its own folder, the game swaps to it in the main menu and joins your server. Your server needs nothing
   for it, and players keep their own install. A server on a version older than 1.2.0 gets the plain dialog: the browser offers the update, or
   says the server is on an older version.
2. **Level.** A server on `klaster` needs the game's DLC, and a player without it is told before anything loads.
3. **Server authorization, legal copy and global bans.** For any non-localhost address, the player's game verifies
   the server's Master-signed lease during the handshake so unauthorized or globally banned servers are refused
   automatically. The game then proves to KCDS Master that its store owns the game and receives a short-lived pass
   bound to this server ([A legal copy of the game](licence.md)). The native `kcd2s-server` binary verifies that pass
   before any scripting hooks run. Without a valid pass they see "This copy cannot be verified". A player on the
   [central ban list](licence.md#central-bans) gets no pass, and a player globally banned while already online is
   automatically evicted within about 15 seconds.
4. **Password,** if the server has one: "The gate is locked", with a password field ([Password](server.md#password)).
5. **This server's bans,** from `bans.json` and the Bans tab of [KCDS-Admin](server.md#kcds-admin). A ban on any of the player's identifiers refuses
   them, showing its reason and end.
6. **Verified Discord,** if `requireDiscord` is on ([Verified Discord accounts](server.md#verified-discord-accounts)).
7. **Free place.** A full server puts the player in its line ([Join queue and whitelist](join-queue.md)).
8. **Whitelist,** if there is one: only those listed by Steam id or nickname.
9. **Your resources.** All `playerConnecting` handlers run, and any can refuse with a reason or show the waiting player a line:

   ```js
   kcds.core.Events.on('playerConnecting', async (request) => {
     request.update('One moment, looking you up...');
     if (bans.has(request.steamId)) {
       request.reject('You are banned from this server.');
     }
   });
   ```

10. **Loading.** The game downloads the resources' client files, only changed ones after the first time, then loads the level behind the loading
    screen.

## A token from your own launcher

A community launcher that starts KCDS with `--connect` can add `--join-token <text>`: 1 to 255 letters, digits and `- _ . ~ + / = :`, so
base64, JWT and UUID texts fit. The game sends it to that server only, never to one picked later in the browser, and your
`playerConnecting` handlers read it as `request.joinToken`, `''` without one. The game does not check it, so your resource does,
for example against the tickets your launcher's backend issued:

```js
kcds.core.Events.on('playerConnecting', async (request) => {
  if (!(await launcherTickets.redeem(request.joinToken, request.steamId))) {
    request.reject('Start the game from our launcher.');
  }
});
```

```ts
kcds.core.Events.on('playerConnecting', async (request) => {
  if (!(await launcherTickets.redeem(request.joinToken, request.steamId))) {
    request.reject('Start the game from our launcher.');
  }
});
```

```lua
kcds.core.Events.on("playerConnecting", function(request)
  -- a handler cannot wait, so it answers the promise: the join waits for it
  return launcherTickets:redeem(request.joinToken, request.steamId):next(function(redeemed)
    if not redeemed then
      request:reject("Start the game from our launcher.")
    end
  end)
end)
```

```cs
Events.On("playerConnecting", async (JsValue request) =>
{
    if (!await launcherTickets.Redeem(request["joinToken"].AsString(), request["steamId"].AsString()))
    {
        request.Call("reject", "Start the game from our launcher.");
    }
});
```

## Events on arrival

Once admitted, a player's connection goes through these events in order:

| Event              | When                                                                  | Typical use                                      |
| ------------------ | --------------------------------------------------------------------- | ------------------------------------------------ |
| `playerConnect`    | the connection exists and the inventory too, but the body is loading  | restore a saved inventory                        |
| `playerSpawning`   | their game waits behind the loading screen for a place                | choose it with `player.spawn(position, rotation)` |
| `playerSpawned`    | the body stands in the world                                          | dress them, set their nameplate                  |
| `playerReady`      | the loading screen is down and they can play; also fires in their game | greet them, open a menu                         |
| `playerDisconnect` | they left, but the object still has its last values                   | save what you keep                               |

```js
const { Events, Chat } = kcds.core;

Events.on('playerSpawning', (player) => {
  player.spawn(new kcds.math.Vector3(1652.5, 2151.5, 37.5), { z: 90 });
});

Events.on('playerReady', (player) => {
  Chat.sendToPlayer(player, `Welcome, ${player.nickname}!`);
});

Events.on('playerDisconnect', (player) => {
  savedInventories.set(player.steamId, kcds.players.Inventory.get(player));
});
```

```ts
const { Events, Chat } = kcds.core;

Events.on('playerSpawning', (player) => {
  player.spawn(new kcds.math.Vector3(1652.5, 2151.5, 37.5), { z: 90 });
});

Events.on('playerReady', (player) => {
  Chat.sendToPlayer(player, `Welcome, ${player.nickname}!`);
});

Events.on('playerDisconnect', (player) => {
  savedInventories.set(player.steamId, kcds.players.Inventory.get(player));
});
```

```lua
local Events, Chat = kcds.core.Events, kcds.core.Chat

Events.on("playerSpawning", function(player)
  player:spawn(kcds.math.Vector3.new(1652.5, 2151.5, 37.5), { z = 90 })
end)

Events.on("playerReady", function(player)
  Chat.sendToPlayer(player, "Welcome, " .. player.nickname .. "!")
end)

Events.on("playerDisconnect", function(player)
  savedInventories[player.steamId] = kcds.players.Inventory.get(player)
end)
```

```cs
Events.On("playerSpawning", (Player player) =>
{
    player.Spawn(new Vector3(1652.5, 2151.5, 37.5), new { z = 90 });
});

Events.On("playerReady", (Player player) =>
{
    Chat.SendToPlayer(player, $"Welcome, {player.Nickname}!");
});

Events.On("playerDisconnect", (Player player) =>
{
    savedInventories[player.SteamId.AsString()!] = Inventory.Get(player);
});
```

## Waiting in a lobby

A server that makes a character, logs players in or lets them choose something before they play holds them out of the
world with [`player.setLobby(true)`](/docs/api/player). While held, a player stands in a world of their own: nobody sees,
hears, hits or meets them, nor they anyone. They are frozen, out of voice chat both ways, and their game makes no sound of
the world. `player.setLobby(false)` lets them in, and gives back their dimension, freeze and voice as they were.

- `player.inLobby` says whether a player is held, and the event `playerLobbyChanged(player, held)` follows each change.
- A hold lasts when their world loads again, and ends when they leave.
- Your server's loading page ([`LoadingScreen`](/docs/api/loadingscreen), `kcds.loadingScreen` in `package.json`) stays up
  for as long as they are held, so a client script can show a page of its own there with `LoadingScreen.show(url)`, such
  as a login form or a character creator, and send the result to the server.

Hold a player who has no character yet, and let them in when their client sends one:

```js
const { Events } = kcds.core;
const withCharacter = new Set(); // Steam ids; load and save it with your data

Events.on('playerConnect', (player) => {
  if (!withCharacter.has(player.steamId)) {
    player.setLobby(true);
  }
});

Events.fromClient('myserver:characterMade', (player) => {
  withCharacter.add(player.steamId);
  player.setLobby(false);
});

Events.on('playerLobbyChanged', (player, held) => {
  console.info(`${player.nickname} ${held ? 'waits' : 'comes in'}`);
});
```

```ts
const { Events } = kcds.core;
const withCharacter = new Set<string>(); // Steam ids; load and save it with your data

Events.on('playerConnect', (player) => {
  if (!withCharacter.has(player.steamId)) {
    player.setLobby(true);
  }
});

Events.fromClient('myserver:characterMade', (player) => {
  withCharacter.add(player.steamId);
  player.setLobby(false);
});

Events.on('playerLobbyChanged', (player, held) => {
  console.info(`${player.nickname} ${held ? 'waits' : 'comes in'}`);
});
```

```lua
local Events = kcds.core.Events
local withCharacter = {} -- Steam ids; load and save it with your data

Events.on("playerConnect", function(player)
  if not withCharacter[player.steamId] then
    player:setLobby(true)
  end
end)

Events.fromClient("myserver:characterMade", function(player)
  withCharacter[player.steamId] = true
  player:setLobby(false)
end)

Events.on("playerLobbyChanged", function(player, held)
  print(player.nickname .. (held and " waits" or " comes in"))
end)
```

```cs
var withCharacter = new HashSet<string>(); // Steam ids; load and save it with your data

Events.On("playerConnect", (Player player) =>
{
    if (!withCharacter.Contains(player.SteamId.AsString()!))
    {
        player.SetLobby(true);
    }
});

Events.FromClient("myserver:characterMade", (Player player) =>
{
    withCharacter.Add(player.SteamId.AsString()!);
    player.SetLobby(false);
});

Events.On("playerLobbyChanged", (Player player, bool held) =>
{
    Log.Info($"{player.Nickname} {(held ? "waits" : "comes in")}");
});
```

## Identifying the player

`player.steamId`, or `epicId` for a player who owns the game on Epic, `store` and `storeAccount` come from the licence pass and are verified.
`discordId` is verified when `discordVerified` is true (the player linked their Discord account through the KCDS
Master), else it is what the player's game reports, as `deviceId` always is. `player.identifiers` lists them all ([Identifying a
player](licence.md#identifying-a-player)). Use a verified one for your bans and saved data.

## Troubleshooting

| The player sees                  | Likely cause                                                                                                  |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| the server is not in the browser | `master` is not `true` (it is `false` by default), the server has no [Server token](server.md#server-token), or Master cannot reach it; check for `MASTER listed` in the server log |
| server not authorized or banned  | the server's token is missing, revoked, or its operator left the KCDS Discord, or the server/host is globally banned ([Server token](server.md#server-token)) |
| a time-out when joining          | the UDP port is not open or forwarded, or the address is wrong                                                |
| "This copy cannot be verified"   | their store is offline or signed out, or the copy is not supported ([Stores](licence.md#stores))              |
| "The gate is locked"             | the server has a password                                                                                     |
| a place in a queue               | the server is full (`maxPlayers`)                                                                             |
| a refusal with your text         | one of your `playerConnecting` handlers refused them                                                          |

## The server's refusal texts

These are the exact texts, in the order the server checks. The browser's join popup shows a title for the kind of refusal, such as "The gate is
locked" with a password field, or "Turned away at the gates". The server's text appears below it, in a box headed THE REALM SAYS.

| Check                                                 | The player is told                                                                     |
| ----------------------------------------------------- | -------------------------------------------------------------------------------------- |
| No licence pass                                       | This server only lets in a legally owned game: join through the KCDS launcher.         |
| A broken pass                                         | Your licence pass is not valid. Rejoin through the KCDS launcher.                      |
| A pass the Master did not sign                        | Your licence pass was not signed by the KCDS Master. Rejoin through the launcher.      |
| An old pass                                           | Your licence pass expired or has an invalid lifetime. Rejoin through the launcher.     |
| A pass for another server                             | Your licence pass is for another server. Rejoin through the KCDS launcher.             |
| A pass for another connection                         | Your licence pass is for another connection. Rejoin through the KCDS launcher.         |
| A pass used twice                                     | Your licence pass was already used. Rejoin through the KCDS launcher.                  |
| A store the server does not take (`licence.stores`)   | This server does not let in games from your store.                                     |
| A store that could not confirm the licence            | Your store could not confirm a current game licence.                                   |
| A family-shared copy (`licence.familySharing: false`) | This server does not let in family-shared copies.                                      |
| Sharing not known for the store                       | This server cannot confirm unshared ownership for this store.                          |
| The server's licence settings are broken              | This server cannot validate game licences because its configuration is invalid.        |
| Too many passes at once                               | This server cannot validate another licence pass yet. Please try again shortly.        |
| A password and none given                             | This server asks for a password.                                                       |
| A wrong password                                      | Wrong password.                                                                        |
| A ban                                                 | You are banned from this server: Cheating. Until 2026-10-26 21:00 UTC. (a permanent ban has no "Until") |
| Not on the whitelist                                  | The whitelist's `reason`, or: This server only admits listed players.                  |
| `request.reject(reason)`                              | Your `reason`, cut to 512 bytes.                                                       |
| A `playerConnecting` handler that throws              | No text; the server log has the error.                                                 |

Each refusal goes to the server log with its cause, for example `playerConnecting refused request 3: licence wrongServer`, `... : wrong password`,
`... : banned (2ad9433eed394c0c)` or `... : not on the whitelist`.

Reference: [Bans](/docs/api/bans).
