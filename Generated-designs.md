# Generated designs

*New in 0.4.0: in the source on GitHub now, in the next release.*

The designer can make a whole plan by itself from a **style**, a **purpose**
and a **seed**: the hull, the corridors, rooms off the corridors (each with
its own door), windows, stairs or ladders between the floors, the way in,
and paint. What comes out is an ordinary plan. It opens in the designer and
is changed like anything drawn by hand, and the build, furnishing and checks
after it are the usual ones.

The same seed and settings always give the same plan, so a seed you like can
be noted down and made again.

## Three ways to use it

* **In the designer:** *File > Generate a building or ship...* Pick what to
  make, the style, what it is for, the look and (for a ship) the consoles,
  and press *Generate*. When more than one
  try is built and checked (3 by default), they are shown side by side,
  each from three sides, with a 3D view of the one picked: choose one and
  press *Use*. It replaces the plan that is open; *Edit > Undo* brings that
  back.
* **On the command line:**
  `shipgen generate-plan <plan.json> [--kind building|ship] [--style <key>] [--seed <n>] ...`
  (see below). `shipgen generate-plan --list` lists the styles.
* **Through an AI assistant:** the `generate_plan` tool takes the same
  settings (see [Designing with an AI assistant](Designing-with-an-AI-assistant)).

## The styles

### Buildings

| Style | Key | For (default) | Paint (default) | What it makes |
|---|---|---|---|---|
| Modern towers | `modern` | office block | Minimalist | A base over the whole site with one or more towers on it; ribbon windows. |
| Stepped tiers | `stepped` | office block | Art Deco | Tiers that step in every few floors, ending in a spire. |
| Courtyard wings | `courtyard` | barracks | Brutalist | Wings round a courtyard: an L, a U or closed, with corner pavilions. |
| Apartment slabs | `residential` | residential | Cozy neon | Narrow slabs of flats, daylight in every one, side by side on a podium with the lobby. |
| Factory hall | `factory` | factory | Industrial | A big production hall with rows of roof lights, an office block at the front, chimneys at the back. |
| Coal or gas power plant | `combustion` | power plant | Industrial | A turbine hall, a tall boiler house, chimneys with red bands, coal silos or round gas tanks. |
| Fission power plant | `fission` | power plant | Brutalist | A turbine hall, the reactor's domed containment, cooling towers. |
| Fusion power plant | `fusion` | power plant | High-tech | A control building, the reactor's ring with a steady glow, rows of radiator fins. |
| Wind farm | `wind` | power plant | Minimalist | A control building, a battery hall and a row of wind turbines. |
| Solar tower | `solar` | power plant | Solarpunk | A control building, storage tanks, and a field of mirrors round a tower with a glowing receiver. |
| Hydroelectric dam | `hydro` | power plant | Brutalist | A dam with a spillway, the powerhouse and its penstocks at the foot. |

The power plant styles set the game's industry to match (coal or natural
gas, nuclear, wind, solar, hydroelectric) and size the generator and battery
for it: the game wants the battery to hold what the generators make, and
that differs a lot between the kinds. Wind and solar need the most battery,
which is why they come with a battery hall or storage tanks.

### Ships

| Style | Key | For (default) | What it makes |
|---|---|---|---|
| Cruiser with pods | `cruiser` | military frigate | A long hull tapering to a flat nose, the decks narrower upwards, engine pods on pylons aft. |
| Wedge with a tower | `wedge` | military frigate | A wedge narrowing to a point, each deck smaller; aft a tower: a neck with a wider bridge head on it and two sensor domes on top (4 decks or more). |
| Freighter | `freighter` | cargo hauler | A boxy hull with big holds and a bridge block on top at the bow. |
| Saucer and engineering hull | `saucer` | science lab | Proportions measured from reference models: a saucer at the bow 0.4 to 0.5 of the length with a ring corridor, by the seed round (original-inspired), wider than long (Galaxy-inspired) or a little narrower (Sovereign- and Intrepid-inspired); a slim engineering hull from under the saucer's aft half; two nacelles 0.4 to 0.55 of the length making the stern, level with the saucer or above it on pylons, clear of its rim. More decks make the engineering hull deeper; the saucer keeps 2 decks (3 from 6 decks up). |
| Rocket | `tailsitter` | patrol cutter | A classic rocket standing on its tail: a round body 40 ft across and 10 to 12 times as tall (up to 48 decks), a pointed nose, four swept fins at the foot (on the axes or the diagonals, by the seed), the drive under the lowest deck. Taller than the game's 119 ft, so built in space. |
| Expanse-style tower | `expanse` | military frigate | Decks across the thrust, about three times as tall as wide, the drive at the foot, point defence turrets, few windows. By the seed (or `--width`) a corvette (Rocinante-inspired, 15 decks: an octagon with a narrower upper third, a keel gun up one side, pods on the diagonals, landing struts), a light cruiser (Morrigan-inspired, 20 decks, three-sided with pods on its corners) or a battleship (Donnager-inspired, 26 decks: a wide aft block with four big drive pods on its corners, a narrower middle and a long slim bow). |
| Carrier | `carrier` | military frigate | A tall hangar block aft with two or three long flight decks running out from it to the bow (`--towers` sets how many); a hangar opens onto each, a Vehicle Bay with a space vehicle spot and a bay door. On the block a superstructure with the bridge and a mast, engine pods along its sides. 300 ft, so built in space. |
| Long-gun hull | `lance` | military frigate | A long midsection between a wide, flat bow block and a broad drive block with nine nozzles, a spinal gun down deck 2 out to the bow, a ridge on top with the bridge (4 decks). |
| Twin hull | `twin` | colony transport | Two hulls side by side, a bridge deck across them on top. |
| Container hauler | `hauler` | cargo hauler | A crew module at the bow, the drive module at the stern, a spine between them with containers stacked along it; the containers beside the walkway are holds. |
| Ring station | `ring` | science lab | A wheel on the two lowest decks with a ring corridor, spokes to the hub, and the hub rising above with the bridge on top. |
| Spaceplane | `spaceplane` | shuttle | A slim fuselage with a pointed nose, a raised cockpit with a flat front and windows all round, delta wings, twin tail fins and the drive at the stern, a hatch between the nozzles. |
| Dropship | `dropship` | shuttle | A small ship with a vehicle bay at the stern, a ground vehicle spot and a ramp down, the cockpit raised at the bow, engine pods either side. |

Most of a ship's hull is left as volume, which the build shares out
between the ship's systems; the notes say how much (often 70 to 80 %).
Rooms go only where the ship needs them, each of about the size it needs:
the bridge at the front of the top deck (about 250 sq ft and 60 more for
each station), reaching out to the hull wall so that it has windows across
the front and down both sides, one engine room aft on the
lowest deck (refuelling), a sick bay, a transporter room and a galley as
the template has them, and berths for the template's crew: the captain's
stateroom, a cabin for each two officers on the upper decks, one for each
four of the crew or passengers, a barracks for each eight troops. Cargo
goes in the halls (they get the hold's access when there is no hold).
Stations with no room of their own (weapons, sensors, shields) go on the
bridge with the integrated desks. The halls are cut back to what joins the
rooms, the bays and the way in to the ladders. A turbolift of 2 by 2
cells runs through the decks on the same cells, a door onto a hall at each
stop; a ship taller than 29 decks has one for each 29, changing on the
deck where one ends (a lift of 30 stops or more does not read back). Ladders join
the decks and a passage leads out to a hull door. The carrier's hangars and the
dropship's vehicle bay are rooms of their own, with a door onto the corridor,
a bay door out (no ramp on the carrier, a ramp on the dropship) and a vehicle
spot facing out of it.

## Looks and consoles

A look from the style guide does more than paint a generated building: it
also shapes it, from what the style drew. The style's floors keep their
corridors, stairs and rooms; a box is only stepped in where they still fit.

| Look | Shape | On the roofs |
|---|---|---|
| Cozy neon | A small setback every 4 floors; neon along each top floor's edge and up one corner | A neon sign on the front edge |
| Cyberpunk neon-noir | Square corners; neon along each top floor's edge and up one corner | One or two masts with a red light |
| Brutalist | Square corners; every other window | A heavy plant room block |
| Chrome high-tech | Corners cut a cell; windows all along | One or two masts with a red light |
| Art Deco | A setback every 3 floors; corners cut a cell | A tapering spire on the highest roof |
| Gothic | Square corners; windows all along | Pinnacles at the corners, a spire on the highest roof |
| Steampunk | As the style drew it | Chimneys with copper tops |
| Solarpunk | Terraces: the front a cell further back every 2 floors, grass on each step; corners cut 2 cells; windows all along | A roof garden |
| Minimalist | Square corners; windows all along | Nothing |
| Industrial decay | Patches of the band and accent paints on the facades | Vents |
| Gritty street-level | Patches; neon along the top floors' edges | Vents |
| Corporate | Square corners; windows all along | A plant room block |
| Fantasy medieval | Square corners; every other window | Turrets at the corners, slate tops |
| Sci-fi military | Square corners; every other window | Vents |

The stepped style keeps its own tiers and corners. The notes say what the
look did ("The look steps 6 floor outline(s) in", "On the roofs, for the
look: spire (1)").

**Ships** take a look's paint and, unless consoles are chosen, the consoles
that suit it: holographic-look for Chrome; curved for Solarpunk and Minimalist; angular for
Brutalist, Corporate and Cyberpunk; slab for Industrial, Gritty and
military; upright screens for Art Deco, Gothic, Steampunk and Fantasy;
plain integrated desks for Cozy neon. With no look each ship style has its
own:

| Ship style | Consoles |
|---|---|
| Cruiser, wedge | Angular dark consoles (Imperial-inspired) |
| Carrier | Grey block consoles (Stargate-inspired) |
| Saucer | Panel-block consoles (LCARS-inspired) |
| Ring station | Curved consoles (Federation-inspired) |
| Freighter, tail-sitter, hauler, dropship | Utilitarian slab consoles (Expanse-inspired) |
| Spaceplane | Switch-panel consoles (Star Wars-inspired) |
| Long-gun hull | Upright-screen desks (Free Planets-inspired) |
| Twin hull | Integrated desks |

`hazeron` keeps the game's own swivel chairs.

## The settings

| Setting | Command line | What it does |
|---|---|---|
| What to make | `--kind building\|ship` | A building (the default) or a ship. |
| Style | `--style <key>` | One of the keys above; the kind's first if left out. |
| For | `--purpose <template>` | A building or ship template; the style's own if left out. It decides the room types, and for a ship the stations and berths. |
| Seed | `--seed <n>` | The starting seed. |
| Length, width | `--length <length>`, `--width <length>` | The footprint, as `70m` or `230ft` (a bare number is feet); the style's own if left out. The designer's dialog shows meters with *View > Metric units*; the plan tool takes `lengthMeters` or `lengthFeet`. |
| Floors or decks | `--decks <n>` | For a power plant: how tall the chimneys, masts, tower or dam are. The carrier, twin hull and hauler always have 3 decks, the dropship 2 and the spaceplane 2. |
| Towers | `--towers <n>` | Modern: towers on the base. Residential: slabs. Factory: chimneys. Combustion: chimneys. Fission: cooling towers. Fusion: radiator fins. Wind: turbines. Solar: rings of mirrors. Carrier: hangars (1 to 3). |
| Wings | `--wings <n>` | Courtyard: 2 to 4 wings. Cruiser: engine pods (0, 2 or 4). |
| Look | `--look <look>` | A look from the style guide (see above); the style's own if left out. |
| Consoles | `--console <style>` | Ships: `hazeron`, `desks`, `curved`, `angular`, `slab`, `upright`, `lcars`, `stargate`, `starwars` or `holographic`; those that suit the look, else the style's own, if left out. |
| Vehicle bays | `--bays none\|ground\|fighters\|both` | Ships: the style's own if left out (the carrier's hangars, the dropship's bay). *Ground*: a bay on the lowest deck at the stern or a side, with a ramp, for bikes, SUVs and APCs. *Fighters*: a bay with a bay door into space on the lowest deck it fits, at a side, and its mirror image where that fits. A bay needs a flat outside wall and about 26 by 45 ft (ground) or 44 by 62 ft (fighters); where the hull is shallower the vehicle stands along the wall. It may take part of a corridor where the rest stays joined to the stairs, or with a way round it. A bay that finds no room counts against a try, so another seed that fits it wins. Slim hulls (the saucer's engineering hull, the rocket, the spaceplane) and the hauler have no room for one. |
| Fighters launched | `--launchers` | Ships: each fighter bay gets a space vehicle launcher beside its spot and a recovery runway out of its door (about 88 by 62 ft; the carrier's hangars widen for it). Where it does not fit, the bay keeps its door. |
| Transporter | `--no-transporter` | Ships: every ship gets a transporter room with its console and pads (a small craft a smaller one with two pads); with this, or *No transporter* ticked on the Ship page, none. |
| Seeds to try | `--tries <n>` | Seeds tried, from the seed up (6 by default). |
| Build and check | `--builds <n>` | How many of the best tries are built and checked (2 by default, 10 to 20 seconds each; 0 for none). |

## How it chooses

Each try is laid out and scored on its own: for a building, floor left out
of rooms; for a ship, hull taken by rooms and halls (volume lost to the
systems) and long halls; and for both, rooms the template wanted but did not
get, stairs that do not fit, and no way in all count against it. A ship's
length and width, when left to the style, are stretched or narrowed by up to
a fifth from seed to seed, so the tries differ in proportion. The best few are then built and checked with the
game's own report: errors count heavily, warnings a little. The one with the
lowest score is kept. The notes say how every try scored and which was kept,
and the build check's warnings for it are listed.

**The game's size limit.** The game takes a building of at most 14 MB (and a
ship of 28 MB). Rooms are the biggest part of that, about 33 KB each, and then
windows, which also need the hull seen through them lined. So the generator
keeps to about 160 rooms and 120 window runs: with more rooms the plan is laid
out again with bigger ones, and with more windows each room keeps one window
in the middle of its outside wall instead of a ribbon. The notes say when
either happened. Long flat facades are broken up (the recessed balconies of
the apartment slabs), because one huge face full of windows costs far more
than several small ones.

## Writing your own styles (planned)

*Not available yet: this is the plan for issue #20.*

The styles are written against a small set of calls, the same ones a style
written in Lua will get. A style only says, deck by deck, where things go;
the rooms, doors, windows, stairs and paint are worked out from that by the
shared code, so a style stays short. The calls as they are now:

| Call | What it does |
|---|---|
| `box(deck, x0, y0, x1, y1, chamfer)` | Hull: a rectangle in cells, its corners cut. |
| `poly(deck, points)` | Hull: any outline in cells. |
| `solid(fromDeck, toDeck, outline)` | Hull with no rooms in it: chimneys, masts, tanks, a dam. |
| `corridor(deck, x0, y0, x1, y1)` | A corridor; rooms are cut off it, each with a door onto it. |
| `stairs(fromDeck, toDeck, x, y)` / `ladders(...)` | Stairs or ladders joining the decks beside a corridor. |
| `passage_out(deck, x, y, dx, dy)` | A passage from a corridor straight out to a hull door. |
| `paint(name, colour, ..., deck, outline)` | A paint of the style's own on part of the hull. |
| `rng:int(lo, hi)`, `rng:chance(p)` | The seed's random numbers, so that a seed always gives the same design. |
| settings | The length, width, decks, towers, wings and look asked for. |

Coordinates are in cells from the footprint's corner, x along the length (fore
for a ship) and y across. Until the Lua styles are in, new styles are added in
`src/plangen.cpp`.
