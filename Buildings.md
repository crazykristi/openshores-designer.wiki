# Buildings

## Buildings

A building blueprint is a **shell**, a **site**, the **hull volume shared out
between the systems**, some **parking** and the **industry** it serves. An
interior is optional: a monument made from a model has no rooms at all.

That is the shape the game wants, and it is the shape of the reference
blueprint in `testdata/aetherite_capitol_reference.SoH`: the Aetherite model as
three hull parts, a site, five ground vehicle parking spots, two space vehicle
landing pads, fourteen offices, an auditorium and the Capitol industry, with
no interior rooms at all.

The brief is the same kind of JSON file:

```json
{
    "name": "Aetherite Capitol",
    "industry": "capitol",
    "groundParking": 5,
    "spaceParking": 2,
    "spacecraftParking": 0,
    "volumes": {
        "offices": 500, "store": 500, "hold": 500, "auditorium": 2000
    }
}
```

The volumes are in cubic metres and are used as they are asked for. Whatever is
left of the hull volume goes to the structure, so the systems always add up to
the size of the building. If the brief asks for more than the building can
hold, it is scaled down and the tool says so.

The game keeps its industry table in its database, which a standalone tool
cannot reach, so the tool installs a small stand-in table to work out whether
a building is useful for anything. When the building cannot serve the
industry it was given, the tool says so.

Building templates: `capitol`, `arena`, `command_post`, `office_block`,
`residential`, `barracks`, `warehouse`, `factory`, `biodome`, `power_plant`, `farm`,
`park`, `street_light`.

A whole building, hull, rooms and all, can also be generated from a style
and a seed: see [Generated designs](Generated-designs).

## Buildings made from a model

A building can be made from a 3D model as well. The model becomes the shell of
the building and the generator finds the room inside it:

```bash
shipgen generate-building \
    --model aetherite_bottom.stl --model aetherite_ring.stl --model aetherite_top.stl \
    --fit 120 --brief capitol.json --out designs/
```

Models that come from a 3D print site are solid objects rather than hollow
shells, so there is no interior to speak of, and a building does not need one.
The model becomes the shell, the site is drawn around it, the parking goes in
front of it and the hull volume is shared out between the systems.

The Aetherite is three files that belong together, so `--model` is given
three times. They are in millimetres, so `--fit` scales the whole assembly.
The three parts keep the positions they have in relation to each other.

The models in `testdata/models` come from the zip files in your `3d models`
folder. `testdata/extract_models.sh` takes them out and gives them sensible
names. `test.sh` also reads every blueprint in
`~/Documents/designs/examplebuildings`, if that folder exists, so that real
building files are exercised as well.

## A building from a base shape

A building does not need a model at all. Give it a primitive instead:

```bash
shipgen generate-building \
    --base hexagon --base-size 160x140 --base-height 28 \
    --brief office_block.json --out designs/
```

The base is a closed solid, so the engine sees a volume and the building is
valid on its own. Models can be added to it one at a time:

```bash
shipgen generate-building \
    --base circle --base-size 400x400 --base-height 8 \
    --model statue.stl --model fountain.stl --fit 120 \
    --brief arena.json --out designs/
```

With a base, every model file is a separate object and they are laid out in a
grid that follows the shape of the base. Without a base, the files are parts
of one model and the first file is the anchor that the others keep their
places around. `--base-together` asks for that parts behaviour even when a base
is given.

In the GUI, the primitive base is the first thing on the building page. The
model list builds up as files are added, and every row can be removed again.

The mesh tool now has working **Simplify** and **Reset** buttons. Removing a
row from its model list removes that model from the assembly as well, and the
remaining models are put together again.

---

