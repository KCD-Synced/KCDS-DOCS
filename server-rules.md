# Server rules

These switches control what the game itself allows players to do on your server.

## The game's interactions

`kcds.players.Interactions` covers the game's single-player prompts. Most start switched off on a
KCDS server until a resource turns them on, for everyone or for one player.

| Name           | What it controls                                          | Starts     |
| -------------- | --------------------------------------------------------- | ---------- |
| `horseWhistle` | the companion key's whistle that calls the player's horse | off        |
| `playerTalk`   | "Talk" and focus chat on another player                   | off        |
| `trespass`     | being inside private and prohibited areas (see below)     | off        |
| `womensClothing` | men putting on clothing made for women (see below)      | off        |
| `cooking`      | the prompt and use key at the game's fires                | on         |
| `smoking`      | the prompt and use key at smokehouses and drying racks    | on         |
| `npcChatter`   | the barks and lines of NPCs                               | on         |
| `pointing`     | the V key points the arm; see [Animations](animations.md) | on         |
| `npcTalk`      | "Talk" on an NPC, the game's own dialogue                 | always off |
| `npcChat`      | focus chat on an NPC, where the game provokes and insults | always off |

`npcTalk` and `npcChat` cannot be turned on, because the game's NPC conversations crashed players'
games.

```js
kcds.players.Interactions.set('horseWhistle', true);
player.setInteraction('playerTalk', true); // this player only; null returns to the server setting
```

```ts
kcds.players.Interactions.set('horseWhistle', true);
player.setInteraction('playerTalk', true); // this player only; null returns to the server setting
```

```lua
kcds.players.Interactions.set("horseWhistle", true)
player:setInteraction("playerTalk", true) -- this player only; null returns to the server setting
```

```cs
Interactions.Set("horseWhistle", true);
player.SetInteraction("playerTalk", true); // this player only; Sdk.Null returns to the server setting
```

With `Interactions.set('smoking', false)`, the use key does nothing at smokehouses and drying racks,
so your own hints are the only prompts there. To stop players gutting animals, call
`kcds.characters.Npc.setHarvestTable({})`; see [NPCs](npcs.md).

## Clothing of the other gender

A woman may always wear clothing made for men, and it is fitted to her body. A man may put on clothing made for women only
where you allow it, for everyone with `Interactions.set('womensClothing', true)` or for one player with
`player.setInteraction('womensClothing', true)`. It is then fitted to his body the same way. Each player's game does the
fitting from its own files, so there is nothing to download.

## Private areas

The game's map marks some areas as private or prohibited, such as houses and the town jail, and warns
a player inside ("You're in a private area!", "You are trespassing"). If you allow a player there, the
warning stays off and the game's AI is told not to react to them.

```js
guard.setTrespassAllowed(true); // this player only
guard.setTrespassAllowed(null); // back to the server setting
kcds.players.Interactions.set('trespass', true); // everyone without their own setting
```

```ts
guard.setTrespassAllowed(true); // this player only
guard.setTrespassAllowed(null); // back to the server setting
kcds.players.Interactions.set('trespass', true); // everyone without their own setting
```

```lua
guard:setTrespassAllowed(true) -- this player only
guard:setTrespassAllowed(null) -- back to the server setting
kcds.players.Interactions.set("trespass", true) -- everyone without their own setting
```

```cs
guard.SetTrespassAllowed(true); // this player only
guard.SetTrespassAllowed(Sdk.Null); // back to the server setting
Interactions.Set("trespass", true); // everyone without their own setting
```

To open a single place, turn this on when a player enters it and off when they leave, using
[Area](/docs/api/area).

To remove only the warning, call `kcds.world.RestrictedAreaMarker.setEnabled(false)`. That affects
everyone, and the game's AI still reacts as usual.

## Camera

Players switch the view with F5: each press goes from the first person to the third person close behind the shoulder,
then farther, then farthest, and back to the first person. `ThirdPerson.setMode` decides what F5 may do: `'disabled'`
keeps the first person, and `'forced'` keeps the third person, so F5 only changes the distance.

The mouse wheel moves the third-person camera too, up to 4 m, and goes between the first and the third person.
`ThirdPerson.setLimits({ maxDistance: 6, wheel: 'distance' })` changes that for everyone and
`player.setThirdPersonLimits` for one player. Players can narrow it further in Settings > KCDS.

Players can also choose free movement there: the body turns to the way they walk and the camera stays. It works out of
combat unless you set `freeMovement` in the same limits to `'always'`, or to `'off'` to forbid it.

```js
kcds.ui.ThirdPerson.setMode('disabled'); // 'allowed' is the default (F5 switches), or 'forced'
kcds.ui.Freecam.setEnabled(false); // the game's photo mode on F1
```

```ts
kcds.ui.ThirdPerson.setMode('disabled'); // 'allowed' is the default (F5 switches), or 'forced'
kcds.ui.Freecam.setEnabled(false); // the game's photo mode on F1
```

```lua
kcds.ui.ThirdPerson.setMode("disabled") -- "allowed" is the default (F5 switches), or "forced"
kcds.ui.Freecam.setEnabled(false) -- the game's photo mode on F1
```

```cs
ThirdPerson.SetMode("disabled"); // "allowed" is the default (F5 switches), or "forced"
Freecam.SetEnabled(false); // the game's photo mode on F1
```

A scripted shot moves one player's camera to a point and later returns it:

```js
const { Vector3 } = kcds.math;

kcds.ui.Camera.startShot(player, {
  position: new Vector3(100, 200, 25),
  lookAt: new Vector3(110, 210, 12),
  fov: 50,
  seconds: 3,
});

setTimeout(() => kcds.ui.Camera.endShot(player), 8000);
```

```ts
const { Vector3 } = kcds.math;

kcds.ui.Camera.startShot(player, {
  position: new Vector3(100, 200, 25),
  lookAt: new Vector3(110, 210, 12),
  fov: 50,
  seconds: 3,
});

setTimeout(() => kcds.ui.Camera.endShot(player), 8000);
```

```lua
local Vector3 = kcds.math.Vector3

kcds.ui.Camera.startShot(player, {
  position = Vector3.new(100, 200, 25),
  lookAt = Vector3.new(110, 210, 12),
  fov = 50,
  seconds = 3,
})

setTimeout(function() kcds.ui.Camera.endShot(player) end, 8000)
```

```cs
Camera.StartShot(player, new
{
    position = new Vector3(100, 200, 25),
    lookAt = new Vector3(110, 210, 12),
    fov = 50,
    seconds = 3,
});

Timers.SetTimeout(() => Camera.EndShot(player), 8000);
```

## Other switches

| Setting                                      | Effect                                                          |
| -------------------------------------------- | --------------------------------------------------------------- |
| `kcds.world.CombatMarker.setEnabled(false)`  | hides the crossed swords under the compass in a fight           |
| `player.setCombatMarker(false)`              | the same for one player; `null` gives them the server's setting |
| `kcds.players.Needs.setEnabled(true)`        | turns on sleep and food needs, which are off by default         |
| `kcds.players.Pickpocketing.setEnabled(...)` | see [Dice and pickpocketing](activities.md)                     |
| `kcds.players.Inventory.setStolenMarks(...)` | see [Dice and pickpocketing](activities.md)                     |

## Rules for one player

See [Restricting a player](player-restrictions.md) for `player.setPace(...)` (no running or sprinting), `setCuffed`
and `putInPillory`, and [Players](players.md) for `kick` and `setKnockoutVision`.

Reference: [Interactions](/docs/api/interactions), [ThirdPerson](/docs/api/thirdperson),
[Freecam](/docs/api/freecam), [Camera](/docs/api/camera), [CombatMarker](/docs/api/combatmarker),
[RestrictedAreaMarker](/docs/api/restrictedareamarker).
