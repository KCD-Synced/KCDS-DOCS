# NPCs

`kcds.characters.Npc` is a character the server spawns and owns. The server holds its health, inventory and orders. The game of
the nearest player within 150 m simulates its body, including walking, pathfinding and fighting, and all other players see what
that game reports. So everyone sees the same NPC.

A player fighting an NPC takes it over: that player's game simulates it for the fight. The people standing within 30 m of
the fight go to that game too, for 45 seconds after the last blow, and so does the NPC that was fought. So the game that
has the fight also has everyone who saw it, and they react to it as the game's own people do: they scream, run away or
call the guards.

A fight between players alone is no crime to the people who see it: they report nobody and call no guards. As soon as
an NPC is in the fight, struck or striking, they report it as the game does. To punish fights between players, a server
script can watch the players' blows (`playerDamage`) and decide itself.

```js
const { Npc } = kcds.characters;
const { Vector3 } = kcds.math;

const guard = Npc.create({
  soul: 'guard',
  name: 'Gate guard',
  nameplate: true,
  position: new Vector3(-2820, -1320, 104),
});

guard.lookAt(player);
guard.say('Halt! Who goes there?');
guard.moveTo(new Vector3(-2830, -1310, 104), { speed: 'walk' });

kcds.core.Events.on('npcDeath', (npc, killer) => {
  console.info(`${npc.name} died`);
});
```

```ts
const { Npc } = kcds.characters;
const { Vector3 } = kcds.math;

const guard = Npc.create({
  soul: 'guard',
  name: 'Gate guard',
  nameplate: true,
  position: new Vector3(-2820, -1320, 104),
});

guard.lookAt(player);
guard.say('Halt! Who goes there?');
guard.moveTo(new Vector3(-2830, -1310, 104), { speed: 'walk' });

kcds.core.Events.on('npcDeath', (npc, killer) => {
  console.info(`${npc.name} died`);
});
```

```lua
local Npc = kcds.characters.Npc
local Vector3 = kcds.math.Vector3

local guard = Npc.create({
  soul = "guard",
  name = "Gate guard",
  nameplate = true,
  position = Vector3.new(-2820, -1320, 104),
})

guard:lookAt(player)
guard:say("Halt! Who goes there?")
guard:moveTo(Vector3.new(-2830, -1310, 104), { speed = "walk" })

kcds.core.Events.on("npcDeath", function(npc, killer)
  print(npc.name .. " died")
end)
```

```cs
var guard = Npc.Create(new
{
    soul = "guard",
    name = "Gate guard",
    nameplate = true,
    position = new Vector3(-2820, -1320, 104),
});

guard.LookAt(player);
guard.Say("Halt! Who goes there?");
guard.MoveTo(new Vector3(-2830, -1310, 104), new { speed = "walk" });

Events.On("npcDeath", (Npc npc, Entity? killer) =>
{
    Log.Info($"{npc.Name} died");
});
```

## Spawning

`Npc.create(options)` requires `position`. The other options are:

- **Body:** `soul` and/or `class`, `appearance`, `outfit`, `wearing`, `faction`
- **Identity:** `name`, `nameplate`
- **Place:** `rotation`, `dimension`, `frozen`, `locomotion`
- **Health:** `health`, `invulnerable`, `lootable`

`soul` is a role or a soul GUID. `class` is `'NPC'`, `'NPC_Female'` or an animal class.

To find and remove NPCs, use `Npc.all(dimension?)`, `Npc.getById(id)`, `Npc.removeAll(dimension?)` and `npc.remove()`.

### Roles

`Npc.roles()` lists kinds of NPC by name: `guard`, `guard_alt`, `knight`, `bandit`, `bandit_alt`, `cuman`, `townsman`,
`townsman_alt`, `townswoman` and `townswoman_alt`. Each is one real soul from the game's tables, so the body already looks right,
and a woman's role has a woman's body. Pass the name as `soul`.

### Nameplates

An NPC can have a player-style name and health bar over its head. Set `nameplate: true`, which is off by default. Then use
`setNameplateText(text)` for a title instead of the name, `setNameplateColor(0xAARRGGBB)` and `setNameplateHealthVisible(false)`.

```js
const captain = kcds.characters.Npc.create({
  soul: 'knight',
  name: 'Hanush',
  nameplate: true,
  position,
});
captain.setNameplateText('Captain of the guard');
captain.setNameplateColor(0xffffd27f);
```

```ts
const captain = kcds.characters.Npc.create({
  soul: 'knight',
  name: 'Hanush',
  nameplate: true,
  position,
});
captain.setNameplateText('Captain of the guard');
captain.setNameplateColor(0xffffd27f);
```

```lua
local captain = kcds.characters.Npc.create({
  soul = "knight",
  name = "Hanush",
  nameplate = true,
  position = position,
})
captain:setNameplateText("Captain of the guard")
captain:setNameplateColor(0xffffd27f)
```

```cs
var captain = Npc.Create(new
{
    soul = "knight",
    name = "Hanush",
    nameplate = true,
    position,
});
captain.SetNameplateText("Captain of the guard");
captain.SetNameplateColor(0xffffd27f);
```

### Which game runs it

The nearest eligible player's game simulates the NPC. That game must have finished loading the world and started gameplay, so a
connection that only receives world data cannot run NPC AI. If no eligible player holds the NPC, it stays at its last reported
state until one is available.

- `npc.pin(player)` keeps it on one player's game for a scene with them. If they walk away, it goes dormant rather than moving to
  someone else. `npc.pin(null)` releases it.
- `npc.locomotion = 'kinematic'` moves it along its orders at their pace on the ground, without walking animations. `'native'`, the
  default, makes it walk. A hen (`class: 'Hen'`) is kinematic by default, because the game's own walk takes a hen its own way
  rather than where it was sent.

## Orders

Orders use the game's own movement and pathfinding.

| Order                               | Effect                                        |
| ----------------------------------- | --------------------------------------------- |
| `moveTo(position, { speed })`       | walks there: `walk` (default), `jog` or `run` |
| `follow(target, { speed, radius })` | trails a player or NPC, 3 m behind by default |
| `flee(from, { speed, radius })`     | runs away, 30 m by default                    |
| `lookAt(target)`                    | turns towards a player, NPC or position       |
| `attack(target, { weapon })`        | fights a living player or NPC within 128 m    |
| `patrol(route, options)`            | walks a route; see below                      |
| `hold()`                            | drops the order and stays still               |
| `teleport(position, rotation)`      | moves it at once                              |

`intent` shows what it was told, and `status` shows progress: `idle`, `running`, then done or failed. `npcIntentDone` fires when an
order ends. `frozen = true` holds it in place but keeps its order.

You can give an order right after `Npc.create`, and it waits for a player's game to simulate the NPC. A new body's game may refuse
a walk at first, so it is retried for a few seconds before `npcIntentDone` reports failure.

A walking NPC (`moveTo`, `flee` and a patrol's legs) steps around a player or another NPC standing in its way, passing about
1.5 m beside it, and then walks on to where it was going. Navmesh path queries handle full-length routes safely (up to
2,048 corners) and are time-sliced across engine frames so NPC `moveTo` routing does not stall the frame.

While `moveTo`, `follow`, `flee` or `patrol` moves it, its brain rests: an NPC in the middle of a conversation or another
activity of the game's own breaks it off and goes, instead of sliding away still talking. The brain runs again when the order
ends (`hold()` or done).

### Tethering

`npc.setTether(point, { at, length }?)` (since 1.3.3) ties an NPC or animal with a rope from its head, or the joint
`at`, to a point in the world, such as a cow at a post. Everyone sees it, including late joiners; it hangs when the
body stands near and pulls straight at `length`. The rope is drawn only and does not hold the body physically, so pair
it with `frozen` or orders, and it clears automatically if the NPC dies. Pass `null` to untie it, and read
`{ at, position, length }` or `null` from `npc.tether`.

```js
npc.setTether({ x: 512.4, y: 1288.1, z: 31.8 }, { length: 2.0 });
```

```ts
npc.setTether({ x: 512.4, y: 1288.1, z: 31.8 }, { length: 2.0 });
```

```lua
npc:setTether({ x = 512.4, y = 1288.1, z = 31.8 }, { length = 2.0 })
```

```cs
npc.SetTether(new { x = 512.4, y = 1288.1, z = 31.8 }, new { length = 2.0 });
```

### Sitting and lying down

`npc.useObject(object, { place, side })` makes an NPC sit on a seat or lie on a bed of a
[smart object](level-editing.md#placing-smart-objects) a script placed, as the game's own people do. It walks to the seat, sits down with the game's
own animation and stays seated. `npc.stopUsingObject()` gets it up again, and `npc.usingObject` says what it uses.
`npcObjectUseStarted` fires when it sits, and `npcObjectUseEnded` when the use ends: `'stopped'`, `'blocked'` (it could
not walk there), `'interrupted'` (another order, a hit, its death, a dimension change, a replaced stand-up animation,
or the object's removal) or `'refused'`. A place takes one NPC at a time, including while it walks there, and a
player who comes later sees the NPC using it. Cancelling an approach with `stopUsingObject()` cancels the walk order.
Once seated or lying, the NPC is on the seat in every game, and when it gets up it stands where the game's own
stand-up ends.

```js
const bench = kcds.world.SmartObject.spawn({ blueprint: 'Bench/bench_2places_low', position: [10, 20, 30] });
const villager = kcds.characters.Npc.create({ position: { x: 14, y: 20, z: 30 } });

villager.useObject(bench);
kcds.core.Events.on('npcObjectUseStarted', (npc) => {
  if (npc === villager) {
    setTimeout(() => villager.stopUsingObject(), 60000);
  }
});
```

```ts
const bench = kcds.world.SmartObject.spawn({ blueprint: 'Bench/bench_2places_low', position: [10, 20, 30] });
const villager = kcds.characters.Npc.create({ position: { x: 14, y: 20, z: 30 } });

villager.useObject(bench);
kcds.core.Events.on('npcObjectUseStarted', (npc) => {
  if (npc === villager) {
    setTimeout(() => villager.stopUsingObject(), 60000);
  }
});
```

```lua
local bench = kcds.world.SmartObject.spawn({ blueprint = "Bench/bench_2places_low", position = { 10, 20, 30 } })
local villager = kcds.characters.Npc.create({ position = { x = 14, y = 20, z = 30 } })

villager:useObject(bench)
kcds.core.Events.on("npcObjectUseStarted", function(npc)
  if npc == villager then
    setTimeout(function() villager:stopUsingObject() end, 60000)
  end
end)
```

```cs
var bench = SmartObject.Spawn(new { blueprint = "Bench/bench_2places_low", position = new[] { 10, 20, 30 } });
var villager = Npc.Create(new { position = new { x = 14, y = 20, z = 30 } });

villager.UseObject(bench);
Events.On("npcObjectUseStarted", (Npc npc) =>
{
    if (npc.Id == villager.Id)
    {
        Timers.SetTimeout(() => villager.StopUsingObject(), 60000);
    }
});
```

The level's own benches, chairs, ground seats and beds work too, and so do its work places: a smith forges at his
anvil, an apothecary works at an alchemy table or a mortar, and a scribe writes at a scribing desk (`scribingTable`)
with a quill until `stopUsingObject` (a scribe finishes writing before standing up).
`kcds.world.SmartObject.levelPlaces(position, radius)` lists the ones near a point, nearest first, as
`{ guid, kind, position, rotation, free }` with `kind` `'seat'`, `'bed'` or `'work'`, `rotation` the place's
facing as a quaternion, and `free` whether no NPC has claimed it; `useObject` takes one. Use `guid` to pick a
particular station or desk. Work places do not count as player seats. Changing the NPC's dimension interrupts the use
and releases the place (and end handlers cannot reserve another place before the change completes).

```js
const villager = kcds.characters.Npc.create({ position: { x: 1995, y: 2536, z: 120 } });
const seat = kcds.world.SmartObject.levelPlaces(villager.position, 20).find(
  (candidate) => candidate.kind === 'seat' && candidate.free,
);
if (seat) {
  villager.useObject(seat);
}
```

```ts
const villager = kcds.characters.Npc.create({ position: { x: 1995, y: 2536, z: 120 } });
const seat = kcds.world.SmartObject.levelPlaces(villager.position, 20).find(
  (candidate) => candidate.kind === 'seat' && candidate.free,
);
if (seat) {
  villager.useObject(seat);
}
```

```lua
local villager = kcds.characters.Npc.create({ position = { x = 1995, y = 2536, z = 120 } })
for _, seat in ipairs(kcds.world.SmartObject.levelPlaces(villager.position, 20)) do
  if seat.kind == "seat" and seat.free then
    villager:useObject(seat)
    break
  end
end
```

```cs
var villager = Npc.Create(new { position = new { x = 1995, y = 2536, z = 120 } });
foreach (var seat in SmartObject.LevelPlaces(villager.Position, 20))
{
    if (seat["kind"].AsString() == "seat" && seat["free"].AsBool())
    {
        villager.UseObject(seat);
        break;
    }
}
```

## Patrol routes

```js
const { PatrolRoute } = kcds.characters;
const { Vector3 } = kcds.math;

const wallWalk = PatrolRoute.create({
  name: 'walls',
  points: [new Vector3(0, 0, 10), new Vector3(30, 0, 10), new Vector3(30, 30, 10)],
  speed: 'walk',
  waitSeconds: 5,
});
guard.patrol(wallWalk);

kcds.core.Events.on('patrolWaypoint', (npc, patrol) => {
  console.info(`${npc.name} at ${patrol.waypointIndex}`);
});
```

```ts
const { PatrolRoute } = kcds.characters;
const { Vector3 } = kcds.math;

const wallWalk = PatrolRoute.create({
  name: 'walls',
  points: [new Vector3(0, 0, 10), new Vector3(30, 0, 10), new Vector3(30, 30, 10)],
  speed: 'walk',
  waitSeconds: 5,
});
guard.patrol(wallWalk);

kcds.core.Events.on('patrolWaypoint', (npc, patrol) => {
  console.info(`${npc.name} at ${patrol.waypointIndex}`);
});
```

```lua
local PatrolRoute = kcds.characters.PatrolRoute
local Vector3 = kcds.math.Vector3

local wallWalk = PatrolRoute.create({
  name = "walls",
  points = { Vector3.new(0, 0, 10), Vector3.new(30, 0, 10), Vector3.new(30, 30, 10) },
  speed = "walk",
  waitSeconds = 5,
})
guard:patrol(wallWalk)

kcds.core.Events.on("patrolWaypoint", function(npc, patrol)
  print(npc.name .. " at " .. patrol.waypointIndex)
end)
```

```cs
var guard = Npc.Create(new { soul = "guard", position = new Vector3(0, 0, 10) });

var wallWalk = PatrolRoute.Create(new
{
    name = "walls",
    points = new[] { new Vector3(0, 0, 10), new Vector3(30, 0, 10), new Vector3(30, 30, 10) },
    speed = "walk",
    waitSeconds = 5,
});
guard.Patrol(wallWalk);

Events.On("patrolWaypoint", (Npc npc, JsValue patrol) =>
{
    Log.Info($"{npc.Name} at {patrol["waypointIndex"]}");
});
```

An NPC copies the route when ordered, so later changes only affect new patrols. `npc.routeState` shows where it is on the route.

## Health and fighting

**Basics:** `health` (0 to 100, where 0 kills), `alive`, `invulnerable` and `fightsBack`. Also `damage(amount, attacker?)`,
`kill(killer?)`, `revive(health?)`, and `setCombatSkill({ defense, damage })`, which sets how well it parries and how hard it
hits. Events are `npcDamage`, `npcDeath` and `npcRevive`.

**Before a hit lands:** `npcHit(npc, attacker, hit)` fires before a blow, a shot, a fall or other harm takes an NPC's
health. Return `false` to refuse it, or set `hit.damage` for the health it takes (`0` takes none); `hit.bodyPart` and
`hit.reason` say where and why. `npcDamage` follows with what the NPC lost.

Three switches control behaviour. Each is true by default, and each is also an option of `Npc.create`. Animals have them too.

| Switch       | When false                                                                                                                                                   |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `brain`      | the game's brain does not run it; no thinking, perceiving, fighting or revenge (`fightsBack` reads false), `attack` is refused, and only your orders move it |
| `targetable` | players cannot lock on to it                                                                                                                                 |
| `attackable` | players cannot fight it: no lock-on, and their blows, shots and horses' hits land nowhere, so it does not react and the game sees no attack to punish        |

**A shopkeeper or quest giver:** use `attackable: false`, since the NPC still talks, walks and trades. Another NPC can still hit it,
so add `invulnerable` if that must not hurt it.

**A mannequin:** given to `Npc.create`, `brain: false` means the brain never starts, and all clients get the NPC with it off, so it
does not take a step or turn first. With `interactable: false` too, it is a mannequin from its first frame, suitable for a preview or
character-creation model. To make it unhurtable by blows, shots, falls and `damage()`, add `invulnerable`. Set to false later on an
NPC whose brain runs, the brain stops at once, the same as one made without it, and `moveTo` still walks it where you send it.

```js
const statue = kcds.characters.Npc.create({
  soul: 'townswoman',
  position: new kcds.math.Vector3(100, 200, 25),
  brain: false,
  targetable: false,
  invulnerable: true,
});

statue.brain = true; // it thinks again
```

```ts
const statue = kcds.characters.Npc.create({
  soul: 'townswoman',
  position: new kcds.math.Vector3(100, 200, 25),
  brain: false,
  targetable: false,
  invulnerable: true,
});

statue.brain = true; // it thinks again
```

```lua
local statue = kcds.characters.Npc.create({
  soul = "townswoman",
  position = kcds.math.Vector3.new(100, 200, 25),
  brain = false,
  targetable = false,
  invulnerable = true,
})

statue.brain = true -- it thinks again
```

```cs
var statue = Npc.Create(new
{
    soul = "townswoman",
    position = new Vector3(100, 200, 25),
    brain = false,
    targetable = false,
    invulnerable = true,
});

statue.Brain = true; // it thinks again
```

## Foes and factions

An NPC with an `aggroRange` (in metres, 0 to 50; 0, the default, never) looks around twice a second and
attacks the nearest player or NPC it is hostile to: a member of a hostile faction, any player while
`npc.hostile` is `true`, or someone named with `npc.hostileTo(target)` (`hostileTo(target, false)` takes it
back). When an NPC of its own or a friendly faction within that range is struck in a fight, it attacks the
striker. `npc.isHostileTo(target)` says whether it would. Each such attack raises
`npcAggro(npc, target)` first: return `false` to refuse it, and the same attack is not offered again for 5
seconds.

Factions are numbers from 1 to 65535. `Faction.setRelation(a, b, relation)` sets how two of them stand to
each other, both ways: `'hostile'` (NPCs of one with an `aggroRange` attack the members of the other),
`'friendly'` (they help each other in a fight) or `'neutral'` (the default). It lasts until changed or until
the resource that set it stops. `Faction.relation(a, b)` reads one, and `Faction.relations()` lists every
pair that is not neutral as `{ a, b, relation }`. A faction is friendly to itself, and 0 (no faction) is
neutral to every faction.

## A day of their own

`npc.setSchedule(entries)` gives an NPC a day by the world clock: up to 48 entries, each with an `hour` (0 to
below 24) and a `position`. When the world's hour reaches an entry the NPC is ordered there, with `useHere`
when the entry has an action (`fragment`, `tags`, `clip`, `loop`, `facing`) and `moveTo` otherwise (`speed`,
`radius`, `pathfinding`), and `npcScheduleEntry(npc, entry)` follows. Setting a schedule orders the entry that
holds now at once; before the day's first entry the last one holds, from the evening before. Between entries
the NPC keeps whatever order it has, so a script may give it others until the next entry comes. `null` or `[]`
removes the schedule.

`npc.useHere(position, options)` walks to any spot, not only a smart object, and does something there: once
it has arrived it turns to `facing` (when given) and plays the fragment or clip, as `playAnimation` does.
`npcIntentDone` reports how the walk ended and `npcAnimationEnd` how the action did. A walk that ends blocked
or is replaced by another order plays nothing.

To plan a walk yourself, a client script asks its game's navmesh: `Terrain.findPath(from, to)` answers
`{ reaches, points }`, the way the game's NPCs would walk it (`reaches` is `false` when the goal cannot be
walked to, and the points end where the search came nearest; routes up to 2,048 corners are returned safely),
and `Terrain.nearestWalkable(at, reach)` the
nearest point where an NPC can stand. Both answer `null` where the navmesh is not loaded in that game.

## Looks, loot and interaction

- `setAppearance(...)`, `setOutfit(preset)` and `wear(itemClasses)` change its look.
- `getInventory()` shows what it carries. Players can search a dead, `lootable` NPC, where `npcLoot` can refuse and `npcLooted` follows.
- `playAnimation(fragment, { tags })` plays a Mannequin fragment, as for players, and `playAnimation('', { clip })` plays a clip.
- `say(text)` speaks.
- With `interactable`, pressing the use key on it fires `npcInteract`.
- `nameShown = false` (or `nameShown: false` in `Npc.create`) leaves its name out of the bottom right corner of the HUD when a player looks at it; its prompts stay.

## Animals

The server can populate the world with animals from the game's spawn points around players.

```js
const { Npc } = kcds.characters;

Npc.setAnimalPopulation({ enabled: true });
Npc.setAnimalSpecies('Wolf', 50); // half as many wolves
Npc.setHarvestTable({ Boar: [{ item: 'boarMeat', amount: 2 }] });
```

```ts
const { Npc } = kcds.characters;

Npc.setAnimalPopulation({ enabled: true });
Npc.setAnimalSpecies('Wolf', 50); // half as many wolves
Npc.setHarvestTable({ Boar: [{ item: 'boarMeat', amount: 2 }] });
```

```lua
local Npc = kcds.characters.Npc

Npc.setAnimalPopulation({ enabled = true })
Npc.setAnimalSpecies("Wolf", 50) -- half as many wolves
Npc.setHarvestTable({ Boar = { { item = "boarMeat", amount = 2 } } })
```

```cs
Npc.SetAnimalPopulation(new { enabled = true });
Npc.SetAnimalSpecies("Wolf", 50); // half as many wolves
// A dictionary keeps its keys as written ("Boar"); an anonymous object's names start lower-case.
Npc.SetHarvestTable(new Dictionary<string, object> { ["Boar"] = new[] { new { item = "boarMeat", amount = 2 } } });
```

The classes are `Boar`, `CattleBull`, `CattleCow`, `Dog`, `Hare`, `Pig`, `Raven`, `RedDeerDoe`, `RedDeerStag`, `RoeDeerBuck`,
`RoeDeerHind`, `SheepEwe`, `SheepRam`, `WildDog` and `Wolf`. `Npc.animals()` lists the spawned animals as `Npc` objects. `Hen` is
an animal class for your own NPCs (`Npc.create({ class: 'Hen', position })`): the population does not spawn hens, and the game's
own chicken flocks stay off on KCDS.

### Carcasses

`npcHarvest` and `npcHarvested` follow a player skinning a carcass. A population animal is not `lootable`, so its carcass offers Gut
but not Search. Set `npc.lootable = true` on one players should search.

Until a resource calls `Npc.setHarvestTable`, a carcass gives what the game gives for that animal: the meat, skin and other parts
`npc.lootOf()` lists, without the trophies and special parts (`special_...`), which the game keeps for a skilled hunter. An animal
made with only a class gets its class's yield. The hen and the raven give nothing. Your own table replaces all of it.

A dead animal with `lootable = false` and nothing to harvest offers neither prompt. That happens if your table leaves its class out,
or it was already harvested. `Npc.setHarvestTable({})` turns off gutting for all animals. Any hints your server puts on the carcass
are then the only prompts there.

An `npcHarvest` handler can return its own yield for this harvest, as `{ items: [{ item, amount }] }`. It can have up to 16 rows,
checked like the table's. The class must still be in the table, and `[]` is enough.

```js
kcds.core.Events.on('npcHarvest', (player, npc) => {
  if (npc.actorClass !== 'Boar' || player.getStat('survival') < 10) {
    return;
  }
  return {
    items: [
      { item: 'boarMeat', amount: 4 },
      { item: 'boarKidney', amount: 1 },
    ],
  };
});
```

```ts
kcds.core.Events.on('npcHarvest', (player, npc) => {
  if (npc.actorClass !== 'Boar' || player.getStat('survival') < 10) {
    return;
  }
  return {
    items: [
      { item: 'boarMeat', amount: 4 },
      { item: 'boarKidney', amount: 1 },
    ],
  };
});
```

```lua
kcds.core.Events.on("npcHarvest", function(player, npc)
  if npc.actorClass ~= "Boar" or player:getStat("survival") < 10 then
    return
  end
  return {
    items = {
      { item = "boarMeat", amount = 4 },
      { item = "boarKidney", amount = 1 },
    },
  }
end)
```

```cs
Events.On("npcHarvest", (Player player, Npc npc) =>
{
    if (npc.ActorClass != "Boar" || player.GetStat("survival") < 10)
    {
        return null;
    }
    return (object)new
    {
        items = new[]
        {
            new { item = "boarMeat", amount = 4 },
            new { item = "boarKidney", amount = 1 },
        },
    };
});
```

## The level's people

People the level places are server NPCs, the same for all players. They appear around players at their level positions and go when
nobody is near. They walk a relaxed round of neighbouring places, a patrol that a script can replace with any order. They do not
follow the level's daily schedules, and people a quest stages, such as an army or siege, are left out.
The level keeps many of its people at a storage spot, where its schedule picks them up, such as a line of guards in a
castle courtyard or a town street's crowd. Since these people do not follow the schedule, each such crowd (people of one
group standing within 2 m of each other) gets at most two of them. The level's stand-ins, such as a replacement guard
for one who is away, are left out. For the level's full population with its daily routines, use
[the game's own people](#the-games-own-people-levelpeople). `Npc.adopt` still takes any of them.
What they say on their own, such as a greeting to a passer-by or a line in a fight, every nearby player sees in the
same bubble over their head and hears in their own voice.
Players cannot talk to them: they show no Talk, Chat or Reply prompt and raise no `npcInteract`. A script that adopts one can
turn it on with `Npc.adopt(guid).interactable = true`.

```js
const { Npc } = kcds.characters;

Npc.setPopulation({ maxPeople: 24, activationRadius: 60, despawnRadius: 90 });
Npc.setPopulation({ share: 50 }); // half of the level's people
Npc.setPopulation({ enabled: false }); // only your own NPCs
```

```ts
const { Npc } = kcds.characters;

Npc.setPopulation({ maxPeople: 24, activationRadius: 60, despawnRadius: 90 });
Npc.setPopulation({ share: 50 }); // half of the level's people
Npc.setPopulation({ enabled: false }); // only your own NPCs
```

```lua
local Npc = kcds.characters.Npc

Npc.setPopulation({ maxPeople = 24, activationRadius = 60, despawnRadius = 90 })
Npc.setPopulation({ share = 50 }) -- half of the level's people
Npc.setPopulation({ enabled = false }) -- only your own NPCs
```

```cs
Npc.SetPopulation(new { maxPeople = 24, activationRadius = 60, despawnRadius = 90 });
Npc.SetPopulation(new { share = 50 }); // half of the level's people
Npc.SetPopulation(new { enabled = false }); // only your own NPCs
```

`share` is the percent of the level's people who get bodies, from 0 to 100 (100 by default): with 50, half of them.
Which ones is fixed by each placement, so every player and every start sees the same people, and a smaller share only
takes people away. It counts the server's own people, not the game's own (`levelPeople`).

`exclude` keeps places empty of the level's people (since 1.2.3): a list of up to 256 areas, as `Area` objects or their ids. A
person whose placement lies inside one gets no body. With `levelPeople`, the game's own people placed there are hidden in every
player's game. Lifting the exclusion brings them back.

```js
const { Npc } = kcds.characters;

// Kuttenberg and Grund stay empty; the villages keep their people.
Npc.setPopulation({ exclude: ['16b7ef9136cb4690', '6c0c8031c0a24813'] });
Npc.setPopulation({ exclude: [] }); // everyone back
```

```ts
const { Npc } = kcds.characters;

// Kuttenberg and Grund stay empty; the villages keep their people.
Npc.setPopulation({ exclude: ['16b7ef9136cb4690', '6c0c8031c0a24813'] });
Npc.setPopulation({ exclude: [] }); // everyone back
```

```lua
local Npc = kcds.characters.Npc

-- Kuttenberg and Grund stay empty; the villages keep their people.
Npc.setPopulation({ exclude = { "16b7ef9136cb4690", "6c0c8031c0a24813" } })
Npc.setPopulation({ exclude = {} }) -- everyone back
```

```cs
// Kuttenberg and Grund stay empty; the villages keep their people.
Npc.SetPopulation(new { exclude = new[] { "16b7ef9136cb4690", "6c0c8031c0a24813" } });
Npc.SetPopulation(new { exclude = new string[0] }); // everyone back
```

`Area.taggedWith('settlement')` lists the towns and villages with their ids.

The same settings can go in `people-population.json` in the resources folder, for example `{ "share": 50 }`. `Npc.placements()` lists the level's people, and
`Npc.adopt(guid, options)` gives one to a script, after which it stays when players leave.

### The game's own people (`levelPeople`)

With `"levelPeople": true` in `server.json`, the people are the level's own instead: each person is the game's own character
with their daily routine (work, meals, sleep) and their own lines. One player's game runs each person near players, normally the
nearest player's, and every other player sees the same person in the same place doing the same thing. When that player leaves or
moves away, another player's game takes the person over where they are. They are server NPCs like the others: `Npc.all()` lists
them, they fight back, and players cannot talk to them. Within 150 m of a player a person is shared (up to 128 at once, which
`Npc.setPopulation` changes); farther away each game keeps them to itself until a player comes near. People a quest stages stay
off, as with the default people.

The dogs the level places (a village's or a farm's dog) are then the game's own too, with the game's brain and their routine,
when the [animal population](#animals) is on: they come with it, and `Npc.setAnimalSpecies('Dog', 0)` keeps them away. Without
`levelPeople`, the population's dogs walk a small round of their own about where they live instead of standing still.

### Where the people spend the night

`npcHouses` in `server.json` says whether the level's people own houses:

- `true`, the default: they do. The game's own people (`levelPeople`) go home at night by their own
  daily routines, as in the game.
- `false`: they own none. At night each of them walks to the nearest of the level's exits, the
  points where its roads leave the map (8 on Trosecko, 13 on Kutnohorsko, the game's own), and goes
  away there. Until the morning none of the level's people comes; then they stand at their places
  again. People a script adopted (`Npc.adopt`) stay.

The night runs from 21:00 to 6:00 of the world's clock (`World.hour`). `people-night.json` in the
resources folder changes it, for example `{ "leaveHour": 22, "returnHour": 5 }` (hours from 0 up to
24; a file the server cannot use is logged and changes nothing).

### Lines the people say

Now and then one of the level's people near a player says a line to them in the game's speech bubble, and every player there
sees the same bubble. The game's own people (`levelPeople`) also keep their own barks and reactions. The lines are yours, in
`people-lines.json` in the resources folder:

```json
{
  "everySeconds": 60,
  "radius": 8,
  "seconds": 5,
  "lines": ["Good day, {player}.", "Mind the mud on the road."],
  "byName": { "Guard": ["Move along.", "Keep your nose clean, {player}."] }
}
```

- `everySeconds` (5 to 3600, 60 by default): about how often a player hears a line, from half to one and a half times it. A
  person who spoke waits as long before speaking again.
- `radius` (1 to 50 m, 8 by default): how near the person must be. The nearest one who may speak does.
- `seconds` (1 to 30, 5 by default): how long the bubble shows.
- `lines`: up to 512 lines of up to 240 bytes; `{player}` is the player's nickname. `byName` gives the people of a name lines of
  their own instead. People a script adopted (`Npc.adopt`) say none of these.
- `"enabled": false` turns the lines off. Without the file, or without lines, nobody speaks them. A file the server cannot use
  is logged and changes nothing.

### A voice line from an NPC

`npc.playVoice(file, options)` plays a spoken line from the NPC's body for the players near it: one of the game's own lines
under `Localization/dialog/`, or an `.ogg` your resource ships. `purpose` picks the game's voice event, which sets how far it
is heard: `'inner'`, `'10'`, `'20'`, `'35'`, `'50'` (the default), `'100'` or `'200'` metres, or `'sfp_dialog'`,
`'sfp_cutscene'` or `'sfp_music'`. `range` sets which players are told, up to 200 m. The line is told once, so a player who
comes near later does not hear it. It returns whether any player was told.

```js
// server: the smith greets whoever is near, in the game's own voice
const smith = kcds.characters.Npc.create({ position: new kcds.math.Vector3(14, 20, 30) });
smith.playVoice('Localization/dialog/smith_greeting_01', { purpose: '20' });
```

```ts
// server: the smith greets whoever is near, in the game's own voice
const smith = kcds.characters.Npc.create({ position: new kcds.math.Vector3(14, 20, 30) });
smith.playVoice('Localization/dialog/smith_greeting_01', { purpose: '20' });
```

```lua
-- server: the smith greets whoever is near, in the game's own voice
local smith = kcds.characters.Npc.create({ position = kcds.math.Vector3.new(14, 20, 30) })
smith:playVoice("Localization/dialog/smith_greeting_01", { purpose = "20" })
```

```cs
// server: the smith greets whoever is near, in the game's own voice
var smith = Npc.Create(new { position = new Vector3(14, 20, 30) });
smith.PlayVoice("Localization/dialog/smith_greeting_01", new { purpose = "20" });
```

## Bodies for one player

For a body only one player sees, such as a preview or a menu guide, see `LocalNpc` in
[Local NPCs and the local player](local-figures.md).

Also: `Npc.setAnimalPopulationEnabled(false)` turns the game's wild animals off (`animalPopulation` reads the settings),
`Npc.animalSpots(level)` lists the game's animal spawn points, and `Npc.harvestTable()` the skinning table. On an NPC,
`combatSkill` is `{ defense, damage }`, `harvestable` says whether its carcass can be skinned now, `lootOf()` lists the
game's loot candidates for an animal without rolling any (the script fills the carcass), and `pinnedTo` is the player
it is pinned to. `PatrolRoute.getByName(name)` finds a route. In a client script, `localNpc.setPosition(position,
rotation)` moves a local NPC.

Reference: [Npc](/docs/api/npc), [PatrolRoute](/docs/api/patrolroute), [LocalNpc](/docs/api/localnpc).
