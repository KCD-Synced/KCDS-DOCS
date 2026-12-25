# HUD and messages

Client scripts can draw on this player's screen using the game's own HUD. The rest of the game's screens have pages of
their own: ["Press [key] to ..." hints](action-hints.md), [Books and letters](books.md),
[Map and compass](world-map.md), [Shooting contests and races](shooting-contests.md) and
[Cutscenes and the character's remarks](story-and-remarks.md).

## Messages

```js
// client
const { Hud } = kcds.ui;

Hud.showNotification('The gates close at dusk.');
Hud.showBanner('Welcome to Kuttenberg', 5000);
Hud.showTutorialHint({
  title: 'Fishing',
  text: 'Stand at the water and cast.',
  durationMs: 10000,
});
```

```ts
// client
const { Hud } = kcds.ui;

Hud.showNotification('The gates close at dusk.');
Hud.showBanner('Welcome to Kuttenberg', 5000);
Hud.showTutorialHint({
  title: 'Fishing',
  text: 'Stand at the water and cast.',
  durationMs: 10000,
});
```

```lua
-- client
local Hud = kcds.ui.Hud

Hud.showNotification("The gates close at dusk.")
Hud.showBanner("Welcome to Kuttenberg", 5000)
Hud.showTutorialHint({
  title = "Fishing",
  text = "Stand at the water and cast.",
  durationMs = 10000,
})
```

```cs
// client
Hud.ShowNotification("The gates close at dusk.");
Hud.ShowBanner("Welcome to Kuttenberg", 5000);
Hud.ShowTutorialHint(new
{
    title = "Fishing",
    text = "Stand at the water and cast.",
    durationMs = 10000,
});
```

The HUD also has the game's perk, combo, reputation and XP notices, such as `notifyPerk` and `notifyXp`, and its
tutorials through `showTutorial(name)`. These calls return `false` when there is no HUD, such as in the main menu
or during a level load.

The game's own progress notices, the new level reached and the "increased" XP bar at the top right when a stat or
skill gains XP, are off on KCDS, so a server decides what its players see. `Hud.setXpNotices(true)` lets them show
on this player's screen for the session, and `Hud.xpNoticesOn()` says whether they do. `notifyXp`, `notifyPerk` and
the perk notice always show.

```js
// client
kcds.ui.Hud.setXpNotices(true);
```

```ts
// client
kcds.ui.Hud.setXpNotices(true);
```

```lua
-- client
kcds.ui.Hud.setXpNotices(true)
```

```cs
// client
Hud.SetXpNotices(true);
```

## Hiding parts of the HUD

```js
// client
kcds.ui.Hud.setHudPart('Compass', false);
```

```ts
// client
kcds.ui.Hud.setHudPart('Compass', false);
```

```lua
-- client
kcds.ui.Hud.setHudPart("Compass", false)
```

```cs
// client
Hud.SetHudPart("Compass", false);
```

Parts include `Compass`, `Stats`, `QAMWeapon`, `QAMFood`, `Subtitles`, `InfoText`, `GameLog`, `Hints`,
`DialogLeft`, `DialogRight`, `Cursor`, `Crime`, `Wanted`, `Buffs`, `Trespassing` and `Vignette`; see
[Hud](/docs/api/hud) for all. A part stays hidden while any resource hides it.

`OpponentHealth` (since 1.2.3) is the opponent's health and how close their guard is to breaking, shown above the
compass in a fight. Hide it when players should not see how hurt the other is:
`kcds.ui.Hud.setHudPart('OpponentHealth', false)`.

`SpeakerName` (since 1.3.1) is the speaker's name before the subtitles, the game's own setting "Speaker name".
While a resource hides it, the setting is held off and the player cannot turn it on in the game's settings. They
get their own choice back when no resource hides it or they leave the server:
`kcds.ui.Hud.setHudPart('SpeakerName', false)`.

### Limiting NPC name distance

`Hud.setNpcNameRange(range)` (since 1.3.3) sets how close a person (an NPC or another player) must be before the
game draws their name in the HUD's bottom-right corner, from 0.5 to 50 metres. Further away the corner shows no
name while interaction prompts stay at the game's normal reach. Pass `null` for the game's own reach again, and
read the current distance with `Hud.npcNameRange()`. Each session starts with the game's own reach.

```js
// client
kcds.ui.Hud.setNpcNameRange(2.5);
```

```ts
// client
kcds.ui.Hud.setNpcNameRange(2.5);
```

```lua
-- client
kcds.ui.Hud.setNpcNameRange(2.5)
```

```cs
// client
Hud.SetNpcNameRange(2.5);
```

### The crosshair while aiming

`Cursor` holds the crosshair and the melee combat star together. Three of its parts can be set on their own:
`CursorCross` (the crosshair), `CursorOutline` (its outline) and `CombatCursorCross` (the melee combat star with its
lock arrows). Instead of `true` or `false`, `'rangedOnly'` shows a part only while the local player aims: a bow, a
crossbow or a gun drawn and aimed, or a siege engine worked. So this hides the crosshair except while aiming and keeps
the combat star in melee:

```js
// client
kcds.ui.Hud.setHudPart('CursorCross', 'rangedOnly');
```

```ts
// client
kcds.ui.Hud.setHudPart('CursorCross', 'rangedOnly');
```

```lua
-- client
kcds.ui.Hud.setHudPart("CursorCross", "rangedOnly")
```

```cs
// client
Hud.SetHudPart("CursorCross", "rangedOnly");
```

For anything else that should follow the aim, `LocalPlayer.aiming` reads it and the client events
`localPlayerAimStart` and `localPlayerAimEnd` tell each change.

`Hud.rect(part)` says where a part of the game's HUD is on the screen, as `{ x, y, width, height }` in pixels of
the game window, read from the game's own HUD, so it follows the resolution and the HUD's scale. Use it to place
your own elements next to the game's: `'vitals'` is the health and stamina frame at the bottom. It is `null` while
the part is not shown.

`Hud.isShown(part)` (since 1.3.3) says whether the game is drawing `'hud'` (the whole HUD), `'vitals'` (the health
and stamina frame) or `'compass'` right now, without waiting for the game. It returns `false` when the game hides
or fades out the part, when a resource hides it with `setHudPart`, or while knocked out. Listen to the client event
`nativeHudShown(part, shown)` to hide or show your own HUD elements in step with it.

```js
// client
kcds.core.Events.on('nativeHudShown', (part, shown) => {
  if (part === 'vitals') {
    console.log(`vitals shown: ${shown}`);
  }
});
```

```ts
// client
kcds.core.Events.on('nativeHudShown', (part: string, shown: boolean) => {
  if (part === 'vitals') {
    console.log(`vitals shown: ${shown}`);
  }
});
```

```lua
-- client
kcds.core.Events.on("nativeHudShown", function(part, shown)
  if part == "vitals" then
    print("vitals shown: " .. tostring(shown))
  end
end)
```

```cs
// client
Events.On("nativeHudShown", (string part, bool shown) =>
{
    if (part == "vitals")
    {
        Log.Info($"vitals shown: {shown}");
    }
});
```

The KCD2 Synced watermark is not a part: the client draws it last, over the game's HUD and every web view, and
nothing turns it off. The [Server hosting rules](/server-rules) forbid hiding or covering it in any other way.

A server script can move it to another corner of the screen, for everyone or for one player. It starts in the
bottom left corner; the voice chat indicator always sits on its side toward the middle of the screen.
`player.watermarkCorner` reads the corner it stands in for a player now: their own, or else the server's.

```js
// Server: the watermark goes to the top right corner for every player.
kcds.world.Watermark.setCorner('topRight');

// One player's own corner, until it is set back with null.
kcds.core.Events.on('playerReady', (player) => {
  if (player.nickname === 'Streamer') {
    player.setWatermarkCorner('bottomRight');
  }
});
```

```ts
// Server: the watermark goes to the top right corner for every player.
kcds.world.Watermark.setCorner('topRight');

// One player's own corner, until it is set back with null.
kcds.core.Events.on('playerReady', (player) => {
  if (player.nickname === 'Streamer') {
    player.setWatermarkCorner('bottomRight');
  }
});
```

```lua
-- Server: the watermark goes to the top right corner for every player.
kcds.world.Watermark.setCorner("topRight")

-- One player's own corner, until it is set back with nil.
kcds.core.Events.on("playerReady", function(player)
  if player.nickname == "Streamer" then
    player:setWatermarkCorner("bottomRight")
  end
end)
```

```cs
// Server: the watermark goes to the top right corner for every player.
Watermark.SetCorner("topRight");

// One player's own corner, until it is set back with null.
Events.On("playerReady", (Player player) =>
{
    if (player.Nickname == "Streamer")
    {
        player.SetWatermarkCorner("bottomRight");
    }
});
```

The corners are `'bottomLeft'`, `'bottomRight'`, `'topRight'` and `'topLeft'`; anything else throws a TypeError.
See [Watermark](/docs/api/watermark).

## The character panel's stats

The inventory's character panel shows each stat in a fixed place with its own icon. `Hud.setCharacterStats`
changes it: `hide` takes a stat off the panel, icon and all, and the stats below it in its column move up; `set`
shows your own label and whole number in a stat's place, such as a server's thirst and needs instead of speech
and noise. The stat names are `'lvl'`, `'health'`, `'exhaust'`, `'hunger'`, `'charisma'`, `'rsb'` (speed),
`'evi'` (visibility), `'con'` (conspicuousness), `'noi'` (noise), `'strength'`, `'agility'`, `'vitality'`
and `'speech'`. The panel fills each time the inventory opens, so call it again when a value changes, and `null`
brings the game's own panel back. `Hud.characterStats()` reads it back.

```js
// client
kcds.ui.Hud.setCharacterStats({
  hide: ['charisma'],
  set: [
    { stat: 'speech', label: 'Thirst', value: 40 },
    { stat: 'noi', label: 'Toilet', value: 75 },
  ],
});
```

```ts
// client
kcds.ui.Hud.setCharacterStats({
  hide: ['charisma'],
  set: [
    { stat: 'speech', label: 'Thirst', value: 40 },
    { stat: 'noi', label: 'Toilet', value: 75 },
  ],
});
```

```lua
-- client
kcds.ui.Hud.setCharacterStats({
  hide = { "charisma" },
  set = {
    { stat = "speech", label = "Thirst", value = 40 },
    { stat = "noi", label = "Toilet", value = 75 },
  },
})
```

```cs
// client
Hud.SetCharacterStats(new
{
    hide = new[] { "charisma" },
    set = new[]
    {
        new { stat = "speech", label = "Thirst", value = 40 },
        new { stat = "noi", label = "Toilet", value = 75 },
    },
});
```

The Player screen's list (Attributes, Derived) follows the same settings: a hidden stat leaves the list, and a set
one shows your label and number in its row. The list fills each time the Player screen opens. The client log names
the stats of both the first time each fills (`HUD character stats: the game's inventory panel rows` and
`the game's Player screen rows`).

The game fills the panel and the list in the same moment when the menu opens, so a resource cannot switch settings
between them. To give the list settings of its own, add `list`: its own `{ hide, set }`, or `null` to leave the game's
list as it is while the panel shows yours.

```js
// client
kcds.ui.Hud.setCharacterStats({
  set: [{ stat: 'speech', label: 'Thirst', value: 40 }],
  list: { hide: ['speech'] },
});
```

```ts
// client
kcds.ui.Hud.setCharacterStats({
  set: [{ stat: 'speech', label: 'Thirst', value: 40 }],
  list: { hide: ['speech'] },
});
```

```lua
-- client
kcds.ui.Hud.setCharacterStats({
  set = { { stat = "speech", label = "Thirst", value = 40 } },
  list = { hide = { "speech" } },
})
```

```cs
// client
Hud.SetCharacterStats(new
{
    set = new[] { new { stat = "speech", label = "Thirst", value = 40 } },
    list = new { hide = new[] { "speech" } },
});
```

### Your own icon on a stat row

A stat you `set` keeps the game's icon unless you pass `icon` (since 1.3.3): a `.dds` your resource lists in the
manifest's `files` (`"files": ["icons/*.dds"]`), named by its path in the resource, or an `img://` address from the
game's files. A square picture of 64 x 64 pixels shows at the size of the game's own icon. Omitting `icon` brings
the game's own icon back. Icons apply to the inventory character panel only; the Player screen's `list` has no icons.

```js
// client: thirst in place of speech, with its own icon
kcds.ui.Hud.setCharacterStats({
  set: [{ stat: 'speech', label: 'Thirst', value: 40, icon: 'icons/thirst.dds' }],
});
```

```ts
// client: thirst in place of speech, with its own icon
kcds.ui.Hud.setCharacterStats({
  set: [{ stat: 'speech', label: 'Thirst', value: 40, icon: 'icons/thirst.dds' }],
});
```

```lua
-- client: thirst in place of speech, with its own icon
kcds.ui.Hud.setCharacterStats({
  set = { { stat = "speech", label = "Thirst", value = 40, icon = "icons/thirst.dds" } },
})
```

```cs
// client: thirst in place of speech, with its own icon
Hud.SetCharacterStats(new
{
    set = new[] { new { stat = "speech", label = "Thirst", value = 40, icon = "icons/thirst.dds" } },
});
```

For other screens, [NativeElement](/docs/api/nativeelement)`.load(clip, picture)` loads a `.dds` or `img://`
picture into a clip once the screen opens and returns `true` when an instance of the element had that clip.

## Screen effects

```js
// client
const { Hud } = kcds.ui;

Hud.startEffect(
  'screenBlood',
  { amount: 0.6 },
  { fadeInMs: 200, durationMs: 1500, fadeOutMs: 800 },
);
Hud.startEffect('colorGrade', { saturation: 0.3, brightness: 0.9 }); // grey and gloomy
```

```ts
// client
const { Hud } = kcds.ui;

Hud.startEffect(
  'screenBlood',
  { amount: 0.6 },
  { fadeInMs: 200, durationMs: 1500, fadeOutMs: 800 },
);
Hud.startEffect('colorGrade', { saturation: 0.3, brightness: 0.9 }); // grey and gloomy
```

```lua
-- client
local Hud = kcds.ui.Hud

Hud.startEffect("screenBlood", { amount = 0.6 }, { fadeInMs = 200, durationMs = 1500, fadeOutMs = 800 })
Hud.startEffect("colorGrade", { saturation = 0.3, brightness = 0.9 }) -- grey and gloomy
```

```cs
// client
Hud.StartEffect("screenBlood", new { amount = 0.6 }, new { fadeInMs = 200, durationMs = 1500, fadeOutMs = 800 });
Hud.StartEffect("colorGrade", new { saturation = 0.3, brightness = 0.9 }); // grey and gloomy
```

The effects are `colorGrade`, `blur`, `ghosting` and `screenBlood`. They combine, and end when your resource stops
or the level changes.

Also on the HUD: the game's notices `notifyPerkUse(icon, name)`, `notifyCombo(icon, name)`, `notifyReputation(eventId,
message)` and `notifyEventResult(type, result, name)`, and `clearNotifications()`; `hideBanner()`, `hideTutorial(name)`,
`closeTutorial()`, `hideCodexHint()`, `hideTutorialHint(id)` and `isTutorialHintShown(id)`; `hudPartShown(name)`;
`setHorseCompare(enabled)` and `isHorseCompare()` for the horse inspect screen; `changeEffect`, `endEffect`,
`endAllEffects` and `effectRunning` for screen effects; `inConversation()` while the player is in one of the game's own
conversations; and `worldToScreen(point)`, a world point's place on the screen in pixels.

Reference: [Hud](/docs/api/hud).
