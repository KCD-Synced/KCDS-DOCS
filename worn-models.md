# Cutting and reshaping clothes

Since 1.4.0 a server script can change the models on a player's body while they wear them: cut a piece of clothing
along a line, and reshape the body together with its hair and clothes. Everyone near sees it, and players who
come later see it as it is by then. The inventory does not change, and a server that calls none of this sees no
difference.

What may be cut, by whom and with which tool is up to your resource: call these from your own command, interaction
or animation, once your script has decided that it is allowed.

## The model's name

Cuts and shapes name a worn piece by the file name of its model, such as `coat02_m_torso.skin`, not by its item class.
The game's clothing table, `Libs/Tables/Character/CharacterComponent.xml`, names the models of each piece. For a piece
from a mod it is the `.skin` file your resource ships. The name also holds when the piece is worn fitted to the other
gender.

## Cutting along a line

`player.cutModel(options)` cuts a worn piece and returns the cut's id. The line is drawn on a plane at `origin`, a point
on the cloth in metres in the model's own space: `x` to the side, `y` front and back, `z` up from the feet. `points`
are `{ x, y }` in metres from there, to the right and up as someone who faces the player sees them.

```js
// server: cut a coat off all round, half a metre above the ground, in four seconds
kcds.core.Events.on('playerCommand', (player, command) => {
  if (command !== 'shorten') {
    return;
  }
  player.cutModel({
    model: 'coat02_m_torso.skin',
    origin: { x: 0, y: 0.16, z: 0.5 },
    points: [
      { x: -0.4, y: 0 },
      { x: 0.4, y: 0 },
    ],
    depth: 0.5,
    duration: 4,
  });
});
```

```ts
// server: cut a coat off all round, half a metre above the ground, in four seconds
kcds.core.Events.on('playerCommand', (player, command) => {
  if (command !== 'shorten') {
    return;
  }
  player.cutModel({
    model: 'coat02_m_torso.skin',
    origin: { x: 0, y: 0.16, z: 0.5 },
    points: [
      { x: -0.4, y: 0 },
      { x: 0.4, y: 0 },
    ],
    depth: 0.5,
    duration: 4,
  });
});
```

```lua
-- server: cut a coat off all round, half a metre above the ground, in four seconds
kcds.core.Events.on("playerCommand", function(player, command)
  if command ~= "shorten" then
    return
  end
  player:cutModel({
    model = "coat02_m_torso.skin",
    origin = { x = 0, y = 0.16, z = 0.5 },
    points = { { x = -0.4, y = 0 }, { x = 0.4, y = 0 } },
    depth = 0.5,
    duration = 4,
  })
end)
```

```cs
// server: cut a coat off all round, half a metre above the ground, in four seconds
Events.On("playerCommand", (Player player, string command, string[] args) =>
{
    if (command != "shorten")
    {
        return;
    }
    player.CutModel(new
    {
        model = "coat02_m_torso.skin",
        origin = new { x = 0, y = 0.16, z = 0.5 },
        points = new[] { new { x = -0.4, y = 0 }, new { x = 0.4, y = 0 } },
        depth = 0.5,
        duration = 4,
    });
});
```

- **What comes off:** the inside of a closed line (`closed: true`), or one side of an open line that goes from edge to
  edge: `falls` is `'right'` (the default) or `'left'`, seen in the direction the line is drawn, or `'smaller'` for
  the side with less cloth. A line that ends inside the cloth only opens it.
- **How deep:** `depth` is how far in front of and behind the line's plane the cloth is cut, 0.06 m by default, so the
  back of a coat stays whole. Up to 0.6 m, it goes through to the back.
- **At the back or the side:** `right` and `up` turn the plane. Use `right: { x: 1, y: 0, z: 0 }` for a cut at the back.
- **How it looks:** `look` sets how the cloth opens, and `piece` the weight, the speed and the time on the ground of
  what comes off. [Player](/docs/api/player) lists their values.
- The body and the clothes underneath show where cloth was cut away.
- A cut stays when the piece is taken off and put on again, until `mendModels` or until the player leaves.
  `player.mendModels(model)` makes one piece whole, `player.mendModels()` all of them.

### Slow cuts

With `upTo`, in metres along the line, the blades stop there and wait. `player.continueCut(id, options)` leads them on:
further, another way with new `points`, or back, and the cloth closes behind them. A piece comes off only once the cut
is led to its end.

```js
// server: each /snip cuts 5 cm further along a line of 30 cm
const LINE = 0.3;
const cuts = new Map();

kcds.core.Events.on('playerCommand', (player, command) => {
  if (command !== 'snip') {
    return;
  }
  let cut = cuts.get(player.id);
  if (!cut) {
    const id = player.cutModel({
      model: 'coat02_m_torso.skin',
      origin: { x: 0, y: 0.16, z: 0.8 },
      points: [
        { x: -LINE / 2, y: 0 },
        { x: LINE / 2, y: 0 },
      ],
      upTo: 0,
    });
    cut = { id, steps: 0 };
    cuts.set(player.id, cut);
  }
  cut.steps += 1;
  if (cut.steps < 6) {
    player.continueCut(cut.id, { upTo: cut.steps * 0.05, duration: 1 });
  } else {
    player.continueCut(cut.id, { duration: 1 }); // to the end: the cut is done
    cuts.delete(player.id);
  }
});

kcds.core.Events.on('playerDisconnect', (player) => cuts.delete(player.id));
```

```ts
// server: each /snip cuts 5 cm further along a line of 30 cm
const LINE = 0.3;
const cuts = new Map<number, { id: number; steps: number }>();

kcds.core.Events.on('playerCommand', (player, command) => {
  if (command !== 'snip') {
    return;
  }
  let cut = cuts.get(player.id);
  if (!cut) {
    const id = player.cutModel({
      model: 'coat02_m_torso.skin',
      origin: { x: 0, y: 0.16, z: 0.8 },
      points: [
        { x: -LINE / 2, y: 0 },
        { x: LINE / 2, y: 0 },
      ],
      upTo: 0,
    });
    cut = { id, steps: 0 };
    cuts.set(player.id, cut);
  }
  cut.steps += 1;
  if (cut.steps < 6) {
    player.continueCut(cut.id, { upTo: cut.steps * 0.05, duration: 1 });
  } else {
    player.continueCut(cut.id, { duration: 1 }); // to the end: the cut is done
    cuts.delete(player.id);
  }
});

kcds.core.Events.on('playerDisconnect', (player) => {
  cuts.delete(player.id);
});
```

```lua
-- server: each /snip cuts 5 cm further along a line of 30 cm
local LINE = 0.3
local cuts = {}

kcds.core.Events.on("playerCommand", function(player, command)
  if command ~= "snip" then
    return
  end
  local cut = cuts[player.id]
  if not cut then
    local id = player:cutModel({
      model = "coat02_m_torso.skin",
      origin = { x = 0, y = 0.16, z = 0.8 },
      points = { { x = -LINE / 2, y = 0 }, { x = LINE / 2, y = 0 } },
      upTo = 0,
    })
    cut = { id = id, steps = 0 }
    cuts[player.id] = cut
  end
  cut.steps = cut.steps + 1
  if cut.steps < 6 then
    player:continueCut(cut.id, { upTo = cut.steps * 0.05, duration = 1 })
  else
    player:continueCut(cut.id, { duration = 1 }) -- to the end: the cut is done
    cuts[player.id] = nil
  end
end)

kcds.core.Events.on("playerDisconnect", function(player)
  cuts[player.id] = nil
end)
```

```cs
// server: each /snip cuts 5 cm further along a line of 30 cm
const double Line = 0.3;
var cuts = new Dictionary<double, (double Id, int Steps)>();

Events.On("playerCommand", (Player player, string command, string[] args) =>
{
    if (command != "snip")
    {
        return;
    }
    if (!cuts.TryGetValue(player.Id, out var cut))
    {
        var id = player.CutModel(new
        {
            model = "coat02_m_torso.skin",
            origin = new { x = 0, y = 0.16, z = 0.8 },
            points = new[] { new { x = -Line / 2, y = 0 }, new { x = Line / 2, y = 0 } },
            upTo = 0,
        });
        cut = (id, 0);
    }
    cut.Steps += 1;
    if (cut.Steps < 6)
    {
        player.ContinueCut(cut.Id, new { upTo = cut.Steps * 0.05, duration = 1 });
        cuts[player.Id] = cut;
    }
    else
    {
        player.ContinueCut(cut.Id, new { duration = 1 }); // to the end: the cut is done
        cuts.Remove(player.Id);
    }
});

Events.On("playerDisconnect", (Player player) => cuts.Remove(player.Id));
```

The next cut in the same piece ends one that waits, where it stands. Calling `continueCut` with an id that no longer
waits throws a `RangeError`, so a script with more than one kind of cut has to keep track of them.

To let a hand follow the blades, give `setHandTarget` the cut: `relativeTo: { player, cut }`. See
[Holding a hand at a point](players.md#holding-a-hand-at-a-point).

### The piece that comes off

It falls to the ground as cloth, and `modelPieceFallen(player, piece)` fires once it lies there. `piece` is
`{ cut, model, state, position, area }`, with the area in square metres. The piece is only drawn, by the games that saw
it fall, and disappears after a while (`piece.stays`, 120 seconds by default). For something players can pick up, put an
item in its place:

```js
// server
kcds.core.Events.on('modelPieceFallen', (player, piece) => {
  if (piece.state !== 'lies') {
    return;
  }
  player.setModelPiece(piece.cut, null); // take the drawn piece away
  kcds.world.GroundItem.spawn('bandage', piece.position, {}, piece.area > 0.25 ? 2 : 1);
});
```

```ts
// server
kcds.core.Events.on('modelPieceFallen', (player, piece) => {
  if (piece.state !== 'lies') {
    return;
  }
  player.setModelPiece(piece.cut, null); // take the drawn piece away
  kcds.world.GroundItem.spawn('bandage', piece.position, {}, piece.area > 0.25 ? 2 : 1);
});
```

```lua
-- server
kcds.core.Events.on("modelPieceFallen", function(player, piece)
  if piece.state ~= "lies" then
    return
  end
  player:setModelPiece(piece.cut, nil) -- take the drawn piece away
  kcds.world.GroundItem.spawn("bandage", piece.position, {}, piece.area > 0.25 and 2 or 1)
end)
```

```cs
// server
Events.On("modelPieceFallen", (Player player, JsValue piece) =>
{
    if (piece["state"].AsString() != "lies")
    {
        return;
    }
    player.SetModelPiece(piece["cut"].AsNumber(), null); // take the drawn piece away
    GroundItem.Spawn("bandage", piece["position"], new { }, piece["area"].AsNumber() > 0.25 ? 2 : 1);
});
```

`player.setModelPiece(cut, { holder, hand })` hangs the piece from a player's hand instead, also before it comes off, and
without a `holder` it falls. The event then fires with the `state` `'held'`, and again with `'lies'` when it was dropped.

The player's own game reports the piece, and a modified game can report another size or place, so let your script decide
what the cloth is worth. No event comes for a cut with `duration: 0`.

## Reshaping the body and its clothes

`player.setModelShape(layer, options)` changes the shape of the body, its hair and everything worn on it, smoothly over
`duration` seconds (2 by default). Clothes put on later take the shape too. What a layer does is described in a JSON
file your resource [streams](audio-and-assets.md#adding-game-files-stream), as named parts, and `parts` says how much of
each shows, from 0 to 1.

```js
// server: the file is stream/objects/kcds/bodies/man.json of the resource "bodies"
const file = 'objects/kcds/bodies/man.json';

kcds.core.Events.on('playerCommand', (player, command) => {
  if (command === 'broader') {
    player.setModelShape('body', { file, parts: { waist: 0.5 }, duration: 5 });
  } else if (command === 'asbefore') {
    player.setModelShape('body', null);
  }
});
```

```ts
// server: the file is stream/objects/kcds/bodies/man.json of the resource "bodies"
const file = 'objects/kcds/bodies/man.json';

kcds.core.Events.on('playerCommand', (player, command) => {
  if (command === 'broader') {
    player.setModelShape('body', { file, parts: { waist: 0.5 }, duration: 5 });
  } else if (command === 'asbefore') {
    player.setModelShape('body', null);
  }
});
```

```lua
-- server: the file is stream/objects/kcds/bodies/man.json of the resource "bodies"
local file = "objects/kcds/bodies/man.json"

kcds.core.Events.on("playerCommand", function(player, command)
  if command == "broader" then
    player:setModelShape("body", { file = file, parts = { waist = 0.5 }, duration = 5 })
  elseif command == "asbefore" then
    player:setModelShape("body", nil)
  end
end)
```

```cs
// server: the file is stream/objects/kcds/bodies/man.json of the resource "bodies"
var file = "objects/kcds/bodies/man.json";

Events.On("playerCommand", (Player player, string command, string[] args) =>
{
    if (command == "broader")
    {
        player.SetModelShape("body", new { file, parts = new { waist = 0.5 }, duration = 5 });
    }
    else if (command == "asbefore")
    {
        player.SetModelShape("body", null);
    }
});
```

- **Layers:** a player has up to 8, with names of your choice, so one resource can shape the body and another a dress.
  Each call sets one whole layer: a part you leave out goes back to 0. `null` takes the layer away.
- **Only some models:** `models: ['coat02_m_torso.skin']` keeps a layer to those pieces.
- **Men and women** have bodies of their own, so they need a file each. Choose it by `player.appearance.gender`.
- **Weapons:** a layer for the whole body also moves the weapons worn on it, such as a sword in its scabbard or a bow on the
  back, and a hand that reaches for one. A layer with `models` leaves them where they are.
- Longer or shorter bones change only what is seen. Walking speed, collision, hits and animations that two bodies share
  stay as they are.

### The shape file

Lengths are in metres, on the body as its skeleton stands at rest: `x` to the side, `y` the way it faces, `z` up from the
feet. A file of up to 8 MB with one part that widens the trunk around the waist by up to a tenth:

```json
{
  "version": 1,
  "middle": [0.95, 0, 1.45, 0],
  "limbs": {
    "left_arm": { "from": [0.2, 0, 1.45], "to": [0.7, 0, 1.45] },
    "right_arm": { "from": [-0.2, 0, 1.45], "to": [-0.7, 0, 1.45] }
  },
  "joints": { "Hips": "trunk", "LeftArm": "left_arm", "RightArm": "right_arm" },
  "parts": {
    "waist": { "growth": { "from": 0.8, "step": 0.1, "values": [0, 0.05, 0.1, 0.1, 0.05, 0] } }
  }
}
```

The places here only show the format: measure them on the body you shape.

| Key        | Meaning                                                                                                                 |
| ---------- | ----------------------------------------------------------------------------------------------------------------------- |
| `version`  | `1`                                                                                                                     |
| `middle`   | the trunk's middle line, `[height, depth, height, depth]` at the hips and at the neck                                   |
| `limbs`    | the limbs' middle lines, each `{ from, to, leg? }`                                                                      |
| `joints`   | which limb a joint belongs to, or `"trunk"`; one that is not named goes with the nearest named one above it             |
| `bones`    | the bones whose length parts change, by the joint each ends at: `{ parent, from, to }`                                  |
| `trousers` | the worn models that follow the legs, by file name in lower case without `.skin`; all others hang like a skirt          |
| `spare`    | `{ share, most }`: how much further than the body its clothes move, so the body does not come through                   |
| `fitted`   | the place of every vertex of a worn model, for a piece fitted by hand                                                   |
| `parts`    | up to 8 parts by name; what each can hold is below                                                                      |

| In a part            | Meaning                                                                                                            |
| -------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `growth`             | `{ from, step, values }`: how much the trunk widens at each height; 0.1 is a tenth                                 |
| `limbs`              | the same for each limb, as a list of values spread from its `from` to its `to`                                     |
| `moves`, `limbMoves` | a grid of moves in the space around the trunk or a limb                                                            |
| `hanging`            | a grid used instead of `moves` for clothes that hang                                                               |
| `lengths`            | how much longer or shorter bones from `bones` get, as a share of their length                                      |
| `swings`             | how joints the game lets swing do so: `{ angle, stiffness, damping, gravity }` for each joint; the rest is optional |
| `things`             | small parts of other garments worn on this one; see [Small things on clothes](#small-things-on-clothes)            |

A grid is `{ from, step, size, data }`: `data` is base64 of signed 16-bit numbers, little endian, `x y z` of each point in
tenths of a millimetre, with `x` running first, then `y`, then `z`. `fitted` holds the vertices' places the same way. A
file that cannot be used changes nothing, and the player's client log says why.

### Small things on clothes

Some garments of the game have small things modelled on them: a pouch, a rosary, a knife on its string. A part of a shape
file can name such `things`, up to 8, and put them on another garment. Each player's game takes them from its own files.
They are there while the part has any amount, so your script shows and hides them with `parts`, by what the player has
equipped or by any rule of its own. They go with the garment when it is taken off.

```json
{
  "version": 1,
  "parts": {
    "pouch": {
      "things": [
        {
          "from": "objects/characters/humans/female/clothing/example/dress_a.skin",
          "vertices": [1200],
          "material": "objects/kcds/bodies/pouch.mtl",
          "on": "dress_b.skin",
          "at": [0.15, 0.12, 0.95],
          "swings": { "from": [0.15, 0.12, 1.02], "length": 0.1 }
        }
      ]
    }
  }
}
```

The names and numbers here only show the format. A file whose parts have nothing but `things` or `swings` needs no `middle`
and no `joints`.

| In a thing | Meaning                                                                                                                      |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `from`     | the game path of the `.skin` it is taken from, in lower case                                                                 |
| `vertices` | the number of one vertex in each connected piece of it, up to 256                                                            |
| `material` | the game path of its `.mtl`, in lower case                                                                                   |
| `on`       | the file name of the model it is worn on, in lower case                                                                      |
| `at`       | where its middle goes, on the body at rest; where it was without one                                                         |
| `turn`     | degrees around `x`, then `y`, then `z`                                                                                       |
| `scale`    | its size, 0.1 to 10                                                                                                          |
| `held`     | the place whose cloth carries it, its upper end without one; give things that belong together the same place                 |
| `bends`    | `true` for something long, such as a belt, that bends with the cloth instead of going in one piece                           |
| `swings`   | `{ from, length?, angle?, stiffness?, damping? }` for something that hangs: it swings as the wearer moves                    |
| `shown`    | `"pouch"` or `"bag"`: seen only while the game shows the wearer's own pouch or bag; `"always"` by default                    |

In `swings`, `from` is the place it hangs from, `length` the metres from there to its weight (0.02 to 1, 0.1 by default),
`angle` the degrees it goes at most (1 to 60, 30 by default), `stiffness` how firmly the cloth pulls it back (20 by default)
and `damping` how soon it comes to rest (4 by default). Things that belong together have the same.

- The game gives its fabric colours only to clothes it puts on itself, so a thing can look pale with the game's own
  material. Stream an `.mtl` with the colours you want.
- A thing also stays on a garment that is fitted to the other gender, and goes with the cloth when a shape changes the body.
  At the largest shapes it can stand 2 to 3.5 cm further off the cloth.
- A player wears up to 64 things at a time, from all layers together. Any more are not shown.
- Beyond 30 m other players' things hang still.

## Keeping cuts and shapes

Cuts and shapes last until the player leaves. `player.modelCuts` and `player.modelShapes` give them back as `cutModel` and
`setModelShape` take them, so a script can store them. With `duration: 0` a cut is there at once and nothing falls.

```js
// server
const { Events } = kcds.core;
const kept = new Map();

Events.on('playerDisconnect', (player) => {
  kept.set(player.nickname, { cuts: player.modelCuts, shapes: player.modelShapes });
});

Events.on('playerReady', (player) => {
  const { cuts, shapes } = kept.get(player.nickname) ?? { cuts: [], shapes: [] };
  for (const cut of cuts) {
    player.cutModel({ ...cut, duration: 0 });
  }
  for (const { layer, ...shape } of shapes) {
    player.setModelShape(layer, { ...shape, duration: 0 });
  }
});
```

```ts
// server
const { Events } = kcds.core;
const kept = new Map<
  string,
  { cuts: kcds.players.Player['modelCuts']; shapes: kcds.players.Player['modelShapes'] }
>();

Events.on('playerDisconnect', (player) => {
  kept.set(player.nickname, { cuts: player.modelCuts, shapes: player.modelShapes });
});

Events.on('playerReady', (player) => {
  const { cuts, shapes } = kept.get(player.nickname) ?? { cuts: [], shapes: [] };
  for (const cut of cuts) {
    player.cutModel({ ...cut, duration: 0 });
  }
  for (const { layer, ...shape } of shapes) {
    player.setModelShape(layer, { ...shape, duration: 0 });
  }
});
```

```lua
-- server
local Events = kcds.core.Events
local kept = {}

Events.on("playerDisconnect", function(player)
  kept[player.nickname] = { cuts = player.modelCuts, shapes = player.modelShapes }
end)

Events.on("playerReady", function(player)
  local saved = kept[player.nickname]
  if not saved then
    return
  end
  for _, cut in ipairs(saved.cuts) do
    player:cutModel({
      model = cut.model,
      origin = cut.origin,
      right = cut.right,
      up = cut.up,
      points = cut.points,
      closed = cut.closed,
      falls = cut.falls,
      depth = cut.depth,
      upTo = cut.upTo,
      look = cut.look,
      piece = cut.piece,
      duration = 0,
    })
  end
  for _, shape in ipairs(saved.shapes) do
    player:setModelShape(shape.layer, {
      file = shape.file,
      parts = shape.parts,
      models = shape.models,
      duration = 0,
    })
  end
end)
```

```cs
// server
var kept = new Dictionary<string, (JsValue Cuts, JsValue Shapes)>();

Events.On("playerDisconnect", (Player player) =>
{
    kept[player.Nickname] = (player.ModelCuts, player.ModelShapes);
});

Events.On("playerReady", (Player player) =>
{
    if (!kept.TryGetValue(player.Nickname, out var saved))
    {
        return;
    }
    foreach (var cut in saved.Cuts)
    {
        cut.Set("duration", 0);
        player.CutModel(cut);
    }
    foreach (var shape in saved.Shapes)
    {
        shape.Set("duration", 0);
        player.SetModelShape(shape["layer"].AsString()!, shape);
    }
});
```

A player's joining name comes with their client, so a server with accounts stores these by its own account id. The hand
that holds a piece is not kept.

## Limits and cost

- By default a player has at most 12 cuts at a time, 64 points in a line and 4000 characters for all their cuts as they go
  over the network. `Player.setCutLimits({ cuts, points, size })` changes that for the whole server, up to 256, 512 and
  32000.
- All layers of a player together make a bone at most a tenth longer or shorter. `Player.setShapeLimits({ length })` changes
  that for the whole server, up to 0.5. Further than the default, hands miss what they reach for and feet leave the ground
  or sink into it, so try it with your animations first.
- A finished cut or shape costs little by itself, but a changed model is always drawn in full detail, and many bodies that
  all differ cost more to draw than bodies that share their models.
- Players choose how much of a cut opening their game shows with **Model cuts** (Auto, High, Medium, Low) on the KCDS
  settings page. It never changes the cut itself.

Reference: [Player](/docs/api/player), [Events](/docs/api/events).
