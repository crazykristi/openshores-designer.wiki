# Command line

## Commands

```
shipgen templates                       list the ship templates
shipgen brief <template> <file.json>    write a starting brief
shipgen generate  --model <file.3ds|file.stl|file.obj> [--model <file> ...] | --hull <design.SoH>
                   --brief <file.json> [--out <dir>]
                   [--texture <file.png|#rrggbb>]... [--paint by-face|planar|cylindrical|spherical|keep]
                   [--paint-scale <feet>] [--paint-per-part|--paint-single]
                   [--name <name>] [--layout decks|spine|blocks|auto]
                   [--scale <n>] [--fit <feet>] [--wall <feet>] [--deck <feet>] [--decimate <feet>]
                   [--faces <n>] [--base <shape>] [--base-size <w>x<d>] [--base-height <feet>]
shipgen inspect  <design.SoH>           show what is inside a design
shipgen audit    <design.SoH>           exact check: is the hull solid and is every room inside it
shipgen validate <design.SoH>           run the engine report on a design
shipgen stats    <design.SoH> [--q N]   expected stats at a quality, berth warnings and materials (a guide only)
shipgen plan-tool <plan.json> <tool> [<json arguments>] [--new]
                                        one of the AI's plan tools on a plan file (--list: the tools)
shipgen generate-building --brief <file.json> [--out <dir>]
                   [--model <file>] [--fit <feet>] [--faces <n>]
                   [--texture <file.png|#rrggbb>]... [--paint <mode>] [--paint-scale <feet>]
                   [--base <shape>] [--base-size <w>x<d>] [--base-height <feet>]
shipgen building-brief <template> <file.json>
shipgen generate-plan <plan.json> [--kind building|ship] [--style <key>] [--purpose <template>] [--seed <n>]
                   [--length <ft>] [--width <ft>] [--decks <n>] [--towers <n>] [--wings <n>] [--look <look>]
                   [--tries <n>] [--builds <n>]
                                        a whole plan from a style and a seed (0.4.0; --list: the styles,
                                        see Generated designs)
```

`--scale` means *feet per model unit* for a 3ds file and a plain multiplier for
an stl file. `--wall` is how much hull to leave between the interior and the
hull surface, in feet. `--deck` is the structure thickness between decks.
`--decimate` thins the imported model out by snapping its vertices onto a grid
of that many feet.

The engine refuses designs that are bigger than 28 MB, and a building 14 MB, so
a very detailed model has to be thinned out. The tool does that by itself when
it has to.

**The face budget.** The game copes with up to about 15,000 faces in a
blueprint. Around 5,000 is as much as it is comfortable with and 2,000 is
comfortable indeed. A model that comes in with half a million triangles is
thinned out to fit, and the tool says how many faces it ended up with. The
budget is set with `--faces`; it is 5,000 by default.

**Changing the shape of a model.** A model from a 3D print site is one shape.
The same model can be made into a different shape by moving its vertices
around, which keeps the material and the look of the original while changing
the silhouette. That is how one model gives a set of buildings that look like
they belong together. The graphical tool has a panel for it with a list of
named looks and the numbers behind them; the command line has the same
numbers as options.

| Look | What it gives |
|---|---|
| As it is | The model as it came. |
| Spire | A slender spire. |
| Obelisk | A very slim tower. |
| Column | Almost the same, a little slimmer at the top. |
| Flared | Wide at the top and narrow at the bottom. |
| Spiral | A twisted crystal. |
| Spiral cluster | Three twisted spires around a circle. |
| Cathedral | Four spires around a circle. |
| Ring | Six spires in a wide ring. |
| Tower | Three spires on top of each other, each one smaller. |
| Rough crystal | The surface pushed out and in. |
| Wide hall | A low, wide building. |

`--vary` makes a set of blueprints that are the same look with slightly
different proportions, so a set of buildings can be offered to choose from.
The numbers behind a look can be changed by hand, in the tool or on the
command line.

### Painting a model

A blueprint uses the engine's own texture palette. A face does not carry an
image of its own; it carries a **slot number**, and the palette holds the
image for that slot. The engine has 14 usable user slots, so a model can wear
that many different textures.

The tool fills those slots for you and works out **texture coordinates** for
every hull face, which is the part that is slow and fiddly by hand:

| Option | What it does |
|---|---|
| `--texture <file>` | Adds an image to the next palette slot. A PNG, JPEG, BMP or TGA works. |
| `--texture '#rrggbb'` | Adds a plain colour instead of an image. It becomes a small painted panel tile rather than a flat wash. |
| `--paint by-face` | Lays every face flat on its own and aligns it to the longest axis, so the texture is the same size everywhere and nothing is stretched. This is the default, and it is the one to use when the model is not a simple shape. |
| `--paint planar` | One flat projection, from above. Good for decks and sites. |
| `--paint cylindrical` | Wraps around the model's long axis. Good for fuselages and towers. |
| `--paint spherical` | Wraps around a ball. Good for round hulls. |
| `--paint keep` | Leaves the coordinates that are already there and only sets the slot. |
| `--paint-scale <feet>` | How many feet one repeat of the texture covers. Smaller is finer. |
| `--paint-per-part` / `--paint-single` | One texture per hull part (default), or the first texture on every part. |

The useful unit is the **hull part**, not the face. A model that is already in
parts — the Aetherite is a base, a ring and a top — gets a different texture
for each part, so the ring can be one colour and the top another. A model that
is one piece gets one texture; the tool says so and leaves the others unused
rather than pretending to have used them.

The graphical tool has the same controls in a **Paint** panel on the hull page:
a removable list of textures, **Add a colour...**, the wrapping mode, the
texture size and the per-part checkbox. The 3D preview shows the painted
result, with the hull see-through so that the rooms remain visible.

`shipgen inspect design.SoH` reports the palette and which slots each hull part
uses, and how many of its vertices have texture coordinates. A palette entry on
its own does nothing; the faces have to be given the slot and the coordinates,
and both are checked.

### Taking a model down to a number of faces

A model from a 3D print site has half a million triangles, and the game only
copes with about 15,000 faces. The **mesh tool** does the taking down:

```
shipgen-mesh                         # open it and pick a model
shipgen reduce --model top.stl --faces 2000 --out top_small.stl
```

There are two ways of doing it, and the tool shows both so they can be
compared:

| Method | What it does | How it comes out |
|---|---|---|
| **Quadric error** | The edges are collapsed one at a time, cheapest first, and each corner is put where the surface around it wants it to be. The edge of the model is held in place. | Slow, but the shape survives. On the Aetherite, 670,000 faces become 2,000 with **98.7% of the volume** and a surface that grows by 5%. |
| **Clustering** | The corners are snapped onto a grid and the triangles that go flat are dropped. | Very quick, but the surface goes blocky. The same model comes out with **47% more surface**. |

The tool shows the volume and the surface area before and after, so the damage
can be seen rather than guessed at.

The graphical tool and the blueprint generator use the quadric method too, so
the shells they make keep their shape.

### Tidying a model up

Models that come from the internet are often in a mess, and the mesh tool can
put them right. **Every one of your models has triangles that wind the wrong
way round** — it is what makes parts of a model look inside out — and some of
them have the same triangle twice or triangles with no area at all.

| Button | What it does |
|---|---|
| **Clean up** | Takes away the triangles that have no area and the ones that are there twice. |
| **Close the holes** | Puts a lid over every hole, so that the model is solid from the outside. |
| **Fix windings** | Turns the triangles that wind the wrong way round the other way round, so the model is solid from the outside. |
| **Put on the ground** | Puts the bottom of the model on the ground and the middle of it in the middle, which is where the blueprint generator puts it. |
| **Turn over** | Mirrors the model, for when it has to face the other way. |
| **Smooth shading** | Gives every corner the average of the normals around it, so the model looks smooth rather than faceted. It changes the lighting, not the shape. |

**The model has to be closed.** A model that has holes in it cannot be
measured, and the game cannot tell what is inside it, so the volume comes out
wrong and the rooms do not fit. The blueprint generator therefore puts the
model right before it uses it: it turns the triangles that wind the wrong way
round, and it puts a lid over the holes. It says what it found:

```
note : the model had triangles that were the wrong way round, so the shape was
       not solid from the outside. They have been put right.
note : the model had 555 hole(s) in it, so the volume could not be measured
       properly. Most of them have been closed, but 277 are still open where
       the model is pinched.
```

The repair can be turned off with `--no-repair` on the command line, or with
the "Put the model right" box in the graphical tool.

**Where a model is pinched** — where two sheets of the surface meet at a single
corner — the hole cannot be closed cleanly. Closing those would mean putting a
thin wall right across the model, which would make the volume wrong in a
different way, so they are left open and reported. A model that is closed all
the way round is best made in a modeller rather than here.

The panel on the left also says what it found: the size of the model, how many
corners and edges it has, how many holes it has, how much junk, and whether
the triangles all wind the same way round. `shipgen mesh-info` says the same
thing from the command line.

### A set of buildings

The same model can be made into a set of buildings that all have the same look
but are for different things: a capitol, an arena, an office block. The
graphical tool has a table for it on the building page; the command line
reads a small JSON file.

```
shipgen set-brief      set.json          # writes an example to look at
shipgen generate-set   --set set.json [--out dir]
```

```json
{
    "name": "Aetherite Buildings",
    "fit": 397,
    "faces": 5000,
    "model": [ "bottom.stl", "ring.stl", "top.stl" ],
    "buildings": [
        { "template": "capitol",     "shape": "cathedral", "name": "Crystal Capitol" },
        { "template": "arena",       "shape": "spiral",    "name": "Spiral Arena" },
        { "template": "office_block", "shape": "tower",    "name": "Crystal Tower",
          "variations": 2 }
    ]
}
```

`model` and `fit` can be left out of a building to use the ones at the top.
`variations` makes more than one version of that building.

---

