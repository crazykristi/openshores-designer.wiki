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
  make, the style, what it is for and the paint, and press *Generate*. It
  replaces the plan that is open; *Edit > Undo* brings that back.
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
| Wedge with a tower | `wedge` | military frigate | A wedge narrowing to a point, each deck smaller, a tower aft with the bridge. |
| Freighter | `freighter` | cargo hauler | A boxy hull with big holds and a bridge block on top at the bow. |

Ships get their template's rooms: the bridge at the front of the top deck
with windows across its front, the engine rooms aft on the lowest deck, the
rest by size, and quarters, stores and galleys in what is left. Ladders join
the decks and a passage leads out to a hull door.

## The settings

| Setting | Command line | What it does |
|---|---|---|
| What to make | `--kind building\|ship` | A building (the default) or a ship. |
| Style | `--style <key>` | One of the keys above; the kind's first if left out. |
| For | `--purpose <template>` | A building or ship template; the style's own if left out. It decides the room types, and for a ship the stations and berths. |
| Seed | `--seed <n>` | The starting seed. |
| Length, width | `--length <ft>`, `--width <ft>` | The footprint in feet; the style's own if left out. |
| Floors or decks | `--decks <n>` | For a power plant: how tall the chimneys, masts, tower or dam are. |
| Towers | `--towers <n>` | Modern: towers on the base. Residential: slabs. Factory: chimneys. Combustion: chimneys. Fission: cooling towers. Fusion: radiator fins. Wind: turbines. Solar: rings of mirrors. |
| Wings | `--wings <n>` | Courtyard: 2 to 4 wings. Cruiser: engine pods (0, 2 or 4). |
| Paint | `--look <look>` | A look from the style guide; the style's own if left out. |
| Seeds to try | `--tries <n>` | Seeds tried, from the seed up (6 by default). |
| Build and check | `--builds <n>` | How many of the best tries are built and checked (2 by default, 10 to 20 seconds each; 0 for none). |

## How it chooses

Each try is laid out and scored on its own: floor left out of rooms, rooms
the template wanted but did not get, stairs that do not fit, and no way in
all count against it. The best few are then built and checked with the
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
