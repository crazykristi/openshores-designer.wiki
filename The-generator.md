# The generator

## What the generator does

The rest of this page is mostly about the generator (`shipgen`,
`shipgen-gui`); the designer explains itself in its window, step by step.

| Input | What happens |
|---|---|
| `--model ship.3ds` / `ship.stl` | The model is imported and becomes the hull of the design. The option can be given more than once for a model that is in several files. |
| `--base none\|rectangle\|circle\|hexagon` | Start from a closed primitive instead of a model. Models can be put on it, or it can be the whole hull. |
| `--base-size <w>x<d>` | The footprint of the base in feet, for example `240x120`. |
| `--base-height <feet>` | How tall the base solid is. |
| `--base-separate` / `--base-together` | With a base: place every model file as its own object in a grid, or treat the files as parts of one model. |
| `--hull design.SoH` | The hull of an existing design is reused instead of importing a model. |
| `--texture <file.png\|#rrggbb>` | A texture for the hull. Give it more than once to paint a model that is in parts. Plain colours such as `#3a6ea5` become a painted panel. |
| `--paint by-face\|planar\|cylindrical\|spherical\|keep` | How the textures are wrapped onto the hull. The default, `by-face`, keeps the texture the same size on every face. |
| `--paint-scale <feet>` | How many feet one repeat of the texture covers. Smaller makes the pattern finer. |
| `--paint-per-part` / `--paint-single` | Give each hull part the next texture (the default), or put the first texture on all of them. |
| `--brief brief.json` | The ship's purpose and the rooms and stations it must have. |
| `--layout decks\|spine\|blocks\|auto` | Which layout strategies to run. |
| `--fit <feet>` | Scale the model so that its largest side is this many feet. Handy for models that are in millimetres. |
| `--faces <n>` | How many faces the model may have at most. See below. |
| `--preset <name>` | Put the model into one of the named looks. See below. |
| `--taper <n>` | How wide the model is at the top, as a part of how wide it is at the bottom. |
| `--taper-bottom <n>` | How wide the model is at the bottom. |
| `--twist <degrees>` | How far the model turns about its axis from the bottom to the top. |
| `--repeat <n>` | How many copies of the model are put around a circle. |
| `--repeat-radius <n>` | How far apart the copies are, as a part of the width of the model. |
| `--stack <n>` | How many copies of the model are put on top of each other. |
| `--noise <n>` | How much the surface is pushed out and in. |
| `--stretch <n>` | How tall the model is. |
| `--seed <n>` | The seed for the roughness. The same seed always gives the same shape. |
| `--vary <n>` | Make this many blueprints that are all the same look but slightly different. |
| `--no-repair` | Do not close the holes in the model or put the windings right. |

There is another program as well:

```
shipgen-mesh                     # the mesh tool
shipgen mesh-info --model top.stl
```

It loads a **stl**, **3ds** or **obj** model, takes it down to a number of
faces you choose, and shows you what is left so that you can judge whether the
shape has survived. It can save the result as a binary stl or an obj file.

For every layout strategy the tool produces one `.SoH` file, so a single run
gives you several viable internal geometries to choose from:

* **decks** — horizontal decks stacked on top of each other, rooms side by side
  along the length of the ship.
* **spine** — a corridor down the middle of the ship with rooms alternating
  along the port and starboard sides.
* **blocks** — rooms packed into a two dimensional grid inside each deck.

The tool prints what it managed to fit, what it had to leave out, and what the
engine's own report says about the result.

---

## The brief

A brief is a small JSON file. It can start from a template and then be edited
freely.

```json
{
    "name": "Ironclad",
    "template": "military_frigate",
    "crew": 60,
    "rooms": [
        { "type": "bridge", "label": "Bridge", "count": 1, "size": [44, 34, 13] },
        { "type": "engineering", "label": "Engineering", "count": 2, "size": [54, 34, 15] }
    ],
    "stations": [
        { "type": "helm", "count": 1, "room": "bridge" },
        { "type": "engineer", "count": 2, "room": "engineering" }
    ],
    "berths": { "capt": 1, "officer": 6, "crew": 54, "passenger": 0, "troop": 0 },
    "modules": { "powerPlant": 120, "maneuverDrive": 90 }
}
```

* Room `size` is `[length, beam, height]` in **feet** (design units).
* `priority` (1 is most important) decides which rooms are dropped when the
  hull is too small for all of them. It defaults from the room type.
* Station `room` names the room type the station belongs in. If it is missing,
  the station goes into any room that is free.
* `modules` are hull volume allocations in **cubic meters**. Leave them out and
  the tool works them out from the size of the hull.

### Templates

Spacecraft: `military_frigate`, `cargo_hauler`, `science_lab`,
`colony_transport`, `patrol_cutter`, `shuttle`.

Buildings: `office_block`, `residential`, `barracks`, `command_post`,
`warehouse`, `factory`, `biodome`.

