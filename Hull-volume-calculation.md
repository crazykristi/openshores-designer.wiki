# The hull volume: how the game counts it, and counting it faster

*Written for the OpenShores maintainers, and for anyone who builds very large
ships. December 2026, Shipgen Designer 0.4.1 (preview).*

Shipgen Designer includes a copy of the OpenShores engine's design code
(`third_party/soh`, taken from the public OpenShores source, stable branch).
Its blueprints are checked by the same functions as in the game. One of these
functions, **`AuScParts::HullVolume()`**, took most of the time when building
very large ships. The header already says so:

```cpp
// src/lib/data/designs/auscparts.h, line 670 (OpenShores stable, 1c3109d)
	// Returns the volume of all hull parts, in cubic meters.
	// This is a gruesome function. Cache the result, please.
	quint32 HullVolume() const;
```

Shipgen's copy now counts the same volume **15 times faster on a 1.6 km ship**,
in a tenth of the memory, and since 14 December **over 500 times faster**
(119.5 s down to 0.22 s), fast enough to follow each change in the designer.
**The result is the same, to the cubic meter.** This
page explains how the count works, where the time went, what was changed and
why the result cannot differ. The changes are small, apply to the engine
alone, and could go into OpenShores as they are.

## Results

One full count (`shipgen inspect` on the blueprint, the count timed alone):

| Ship | Before | 13 Dec | 14 Dec (by rows) | Memory before → after | Volume (all) |
|---|---:|---:|---:|---|---:|
| Battlecrab Mk2: 1,600 m long, 118 decks | **119.5 s** | **7.8 s** | **0.22 s** | 927 MB → 82 MB | 3,099,129 m³ |
| Vorlon carrier at 1,200 ft | 1.19 s | 0.18 s | 0.07 s | 110 MB → 56 MB | 396,100 m³ |
| Vorlon carrier at 300 ft | 0.056 s | 0.051 s | 0.047 s | same | 7,880 m³ |

Small ships do not change; the gain grows with the ship's size, as the cost did.
After 14 December the cubes themselves take 0.06 s on the Battlecrab; most of
the 0.22 s is drawing the three silhouettes, which the game does anyway.

A full Shipgen build of the Battlecrab Mk2 asks for the volume many times
(after each hull door, when allotting volume, when checking the design and
the FTL drive). The whole build went **from 1,451 s to 151 s** (and to 120 s
with the count by rows of 14 December), and the
blueprint came out byte for byte the same (with two fixes on Shipgen's own
side, listed at the end).

## How the game counts the volume

For every hull part (`AuScHull::HullVolumeVoxels`, `auscparts.cpp` line 9867
upstream):

1. **Silhouettes.** The hull's faces, together with those of the doors,
   windows, rooms and room voids that lie inside it, are drawn as three
   black-and-white images, one each from above, the side and the front
   (`AuScSilhouette3d`). One pixel is half a meter.
2. **Cubes.** The space within the hull's extents is cut into **1 m cubes**.
   A cube counts as hull if its corner point falls inside all three images
   (`AuScSilhouette3d::IsInside`).
3. **Union.** The cubes of all hull parts are collected in one
   `QMap<AuPoint, bool>`, so a cube inside two parts counts once.

`AuScParts::HullVolume()` then returns the smallest of three numbers: the
number of cubes, the sum of the parts' silhouette volumes, and the volume of
the box round all hulls.

For the Battlecrab Mk2 (measured, with `SHIPGEN_DEBUG`):

* **444 million cubes** to test: its main hull part's box is 1,591 by 778 by
  359 cubes;
* **14.0 million** of them are inside all three images;
* the three estimates are 13,982,017 m³ (cubes), 3,099,129 m³ (the parts'
  silhouette volumes) and 442,167,721 m³ (the box).

Three outlines enclose more than the hull itself, which is why the smallest
of the three numbers is taken. For this ship that is the silhouette
estimate: the 444 million tests were needed only to show that the cube count
was not the smallest.

## Where the time went

1. **Three matrices built for every cube.** `IsInside` builds the three view
   matrices again for every point it is asked about: translations and
   rotations, with sines and cosines. `IsPointInSilhouette` then builds a
   projection matrix and multiplies the two. That is done 444 million times,
   with the same matrices every time.
2. **One `QMap` entry per cube.** Every cube found inside became a node in
   a balanced tree, keyed by three doubles: 14 million allocations and
   frees, and a lookup in that tree for each of the 444 million cubes
   tested. Lookups are O(log n), with cache misses at every step.
3. **Counted again and again.** `AuScDesign::RefreshObstructionsCache()`
   always counts the volume again (`CalcHullVolume`), even when nothing that
   affects it has changed. A tool that refreshes after every change pays the
   full count each time. (Shipgen did so after each hull door; that call is
   fixed on Shipgen's side, see the end.)

## The optimisation in plain words

This section is for readers without a background in algorithms. The code
details follow in the next section.

### Why a bigger ship costs so much more

The game measures the volume by filling the space round the hull with
1 m cubes and asking, for each one, "are you inside the hull?". The number
of cubes grows with length × width × height. So the same ship made twice as
long (and so twice as wide and high) has **8 times** as many cubes, and the
Vorlon carrier at 1,200 ft has **64 times** as many as at 300 ft. A 1.6 km
ship has about 444 million. Whatever is done once per cube is done 450
million times, so even a small waste per cube adds up to minutes.

There are two ways to make this faster. One is to ask fewer questions. The
other is to make each question cheaper. These changes do the second, plus
not asking again when the answer is already known. The method, and so the
answer, stay the same.

### 1. Work out the same thing once, not 444 million times

To answer "is this cube inside?", the game looks at the hull's outline in
three pictures (from above, from the side, from the front), like the shadow
of the ship on three walls. To find where a cube falls in a picture, it
first works out the "camera" for that picture: a small table of numbers
(a matrix) that turns a position in the ship into a position in the picture.
Making that table needs sines and cosines and a dozen multiplications.

The game made the three camera tables **again for every cube**, although
they are the same for every cube of the ship. It is like a baker who works
out the oven temperature from the recipe again before each cookie, instead
of setting the oven once for the whole tray. Now the three tables are made
once, before the loop, and every cube uses them. Each cube's question gets
the same numbers as before, so the same answer, but without the repeated
preparation.

### 2. A checklist instead of an address book

Every cube found inside is written down, so that a cube is never counted
twice (two hull parts can overlap) and so that the cubes can be counted
at the end. The game wrote them in a `QMap`. That is like an address book
kept in alphabetical order: to see whether a cube is already in, you open
it in the middle, go left or right, open the middle of that half, and so on.
With 14 million entries that is about 24 steps for every look-up (because
2²⁴ is about 17 million). It looked up every one of the 444 million cubes it
tested, so that is some ten billion steps. Every entry is also a little
record of its own, somewhere in memory, holding the cube's three coordinates
and the links to its neighbours: about 66 bytes per cube, measured (927 MB
for 14 million).

Now the cubes are kept as a **checklist on squared paper**. Each cube has
a fixed square, worked out directly from its position. Looking it up is one
step: go to the square and see if it is ticked. A square is a single bit,
one eighth of a byte, instead of dozens of bytes. That is why the memory
went from 927 MB to 82 MB, and why most of the time went too: the computer
no longer jumps all over memory to follow the address book's links.

In the terms programmers use, the work per cube went from **O(log n)**
(growing a little with every cube already written down) to **O(1)** (the
same small amount, however many there are). Over hundreds of millions of
cubes, that difference is most of the time.

One detail matters for getting exactly the same count. The address book
says two cubes are the same only if their coordinates are equal **to the
last digit** the computer stores. Two hull parts can arrive at "the same"
position by different sums and end up a hair apart. The game then counts
them as two cubes. The checklist keeps that rule: each distinct coordinate
value gets its own row or column, by its exact stored value, so cubes that
the game counted as different stay different, and the same stay the same.

### 3. Do not count again what has not changed

While a ship is built or edited, the volume is asked for many times: after
each hull door, when the systems are given their volume, when the design is
checked, for the FTL drive. Most of those times nothing that affects it has
changed. The engine's own comment asks for exactly this: *"This is a
gruesome function. Cache the result, please."*

Now the answer is kept along with a **fingerprint** of everything it
depends on: the hull's faces, and the doors, windows and rooms that may
count as inside the hull. The fingerprint is a short code (SHA-1) worked out
from all their corner positions. It changes if even one corner moves by the
smallest amount. Asked again, the count first works out the fingerprint,
which takes milliseconds. If the fingerprint is the same as before, the
kept answer is given. If not, it counts again (now faster), and keeps that
answer too. It is like a "last checked" note on the hull: if nothing on
the list has changed since, the note still holds.

### Why the answer cannot change

All three changes leave the questions themselves alone:

* each cube is still asked "are you inside all three outlines?";
* the question is answered with the same numbers;
* cubes are the same or different by the same rule;
* the final choice between the three volume estimates is untouched.

Only the bookkeeping round the questions changed. That is also why the
result could be checked so simply: the same ships, counted before and after,
give the same volume, and whole builds give the same file, byte for byte.

## The changes in the code

All three are in Shipgen commit
[`08794cd`](https://github.com/crazykristi/openshores-designer/commit/08794cd)
(four files, about 220 lines with comments). Shipgen's files correspond to
OpenShores' as follows:

| Shipgen | OpenShores |
|---|---|
| `third_party/soh/audata/auscparts.h/.cpp` | `src/lib/data/designs/auscparts.h/.cpp` |
| `third_party/soh/aumath/auscsilhouette.h/.cpp` | `src/lib/math/auscsilhouette.h/.cpp` |

### 1. The projections made once

`AuScSilhouette3d` gets a small struct with the three finished projection
matrices, a function that makes them, and an `IsInside` that uses them:

```cpp
struct Projections
{
	AuMatrix4x4 xy, xz, yz;
};
void MakeProjections(Projections& p) const;
bool IsInside(const AuPoint& loc, const Projections& p) const;
```

`MakeProjections` performs exactly the steps `IsInside` and
`IsPointInSilhouette` perform for each point (the same `Translate`,
`RotateX`, `RotateZ`/`RotateY` and `Scale` calls, in the same order, then
`proj *= model`). The matrices hold the same numbers, so each point projects
to the same pixel. `HullVolumeVoxels` makes them once, before its loop. The
original `IsInside(loc)` is unchanged, for its other callers.

### 2. The cubes as bits

`QMap<AuPoint, bool>` is replaced by `AuVoxelSet`, a small class in
`auscparts.h`. It keeps the map's meaning exactly: **two cubes are the same
only when their coordinates are equal as doubles**, as `operator<` on
`AuPoint` decides in the map. Only the storage differs:

* Each coordinate value met along an axis gets a number. The value's exact
  bits are the key, with -0 taken as 0, since `==` has them equal.
* The cubes are bits, in one column of 64-bit words per x and y pair, along
  z.
* `HullVolumeVoxels` looks up the numbers for its x, y and z values once
  before its loop, and the column once for each x and y. In the innermost
  loop that leaves a bit test and, for a new cube, the silhouette test.

Each value is worked out as the original works it out:
`mymin + AuPoint(ix, iy, iz) * voxelSize` is computed one coordinate at a
time (`mymin.x + ix * voxelSize`, and so on). So the cubes of two hull parts
meet, or do not meet, exactly where they did in the map. A cube shared by
two parts still counts once, and two cubes that differ in the last bit of a
coordinate still count twice, as they did. The silhouette test for a cube is
still made with the full point `mymin + AuPoint(ix, iy, iz) * voxelSize`.

`HullVolumeVoxels` is virtual, and its signature changes from
`QMap<AuPoint, bool>&` to `AuVoxelSet&`. The base class returns 0, and
`AuScHull` is the only part that implements it. Both `HullVolume()` and
`HullVolume(QProgressDialog&)` use the new set.

### 3. The result kept while nothing it depends on changes

`HullVolume()` now works out a fingerprint, a SHA-1 hash, of everything the
count reads:

* for each hull part, its key and its faces, serialised with the faces'
  own `operator>>`;
* for each door, window, room and room void, its key, its type, the faces it
  gives to a hull silhouette (`FacesInHullSilhouette`) and the positions of
  its vertices (`VertexIds` and `VertexLoc`, sorted by id), since these
  decide whether it is inside a hull;
* omitted parts are skipped, as the count skips them.

The count is done again (the old body, now `HullVolumeCounted()`) only for a
fingerprint not seen before. Results are kept in a process-wide table behind
a mutex, cleared once it reaches 256 entries. Hashing the parts takes a few
milliseconds even for large ships. The compact old-plan path returns before
any of this, unchanged. The progress-dialog version still counts every time
(it uses the faster count, though).

In the game itself, `AuScDesign` already keeps `m_HullVolume`, but
`RefreshObstructionsCache()` replaces it with a full count every time. The
fingerprint makes those calls cheap when the hull has not changed. A
simpler fix for the game alone would be a "hull changed" flag, if the
editor already knows when hull, room, door or window geometry changes.

## Why the result is the same

* **Same tests.** Every cube the original tested is still tested, with the
  same point and the same matrices, against the same images. The bounds
  checks and the pixel colour check are copied unchanged.
* **Same skipping.** A cube already counted, here or by an earlier hull
  part, is skipped exactly as `voxels.contains(vox)` skipped it, because
  coordinate equality is the same.
* **Same count.** `voxels.size()` is the number of distinct cubes in both.
* **Same remainder.** The silhouette volumes, the extents box and the final
  choice of the smallest number are untouched.
* **Checked.** One count each, before and after, on the Battlecrab Mk2 and
  the Vorlon carrier at 300 and 1,200 ft: the same volumes. Whole builds of
  the Battlecrab Mk2 and the Vorlon at 1,200 ft, before and after: the
  blueprints are byte for byte the same. Shipgen's full test suite passes
  (924 checks, 635 blueprints validated by the engine).

## Counting by rows (14 December)

### In plain words

A cube is inside when it is inside all three outlines. The outline from
above does not care how high the cube is; the one from the side does not
care how far to port; the one from the front does not care how far fore.
So instead of asking each of the 444 million cubes, the count now goes
column by column. For a column standing on one square of the top outline:
if that square is outside, the whole column is out. If it is inside, the
cubes of the column that count are those inside the side outline's row
for that x **and** the front outline's row for that y. Both rows are kept as
strings of bits, 64 cubes to a word, and a computer ANDs two words and
counts the ones in a single step each. The Battlecrab's 444 million tests
become about 7 million word operations.

### Why it is still exactly the game's count

The game does not compute "the outline from above" as a pure function of x
and y. Its side and front views come from rotations by π/2, and in floating
point cos(π/2) is about 6·10⁻¹⁷, not 0. So the pixel a cube falls on in the
side view depends, by a hair, on its y too. A cube whose projection lies
within such a hair of a pixel's edge could round the other way.

The count does not assume that the hair never matters. It checks:

* `AuMatrix4x4::Project` is a fixed chain of multiplications and additions,
  and the rounding to a pixel (`AuPoint::Rounded`, `FROUND`) rounds half away
  from zero. Each step, with floating-point rounding, is **monotonic** in
  each input: moving one coordinate up never moves the result the other
  way. (The bottom row of each matrix is checked to be 0 0 0 1, so there is
  no division by w; otherwise the count falls back to the point tests.)
* The grid's coordinates grow with their index (`mymin.z + iz * voxelSize`),
  so the first and the last are the two ends of the range.
* So for each pixel the count projects the cube at **both ends** of the
  coordinate the view ignores. If both land on the same pixel, every cube
  in between does too, exactly. If not, that pixel is marked unsure, and
  its cubes get the full `IsInside` test, cube by cube, as before.
* The extents tests of `IsInside` (strict, one coordinate each) are folded
  into the rows. The cubes are written into the same `AuVoxelSet`, by the
  same coordinate numbers, so the union over hull parts and its rules on
  equal coordinates are unchanged.

On the Battlecrab, the Vorlon carriers and a thousand random hulls, not a
single pixel was unsure. The fallback is checked anyway: the check below
also counts with one pixel in seven called unsure at random (14 million
cubes point-tested on the Battlecrab) and gets the same cubes.

### Checked

* `shipgen hull-volume-check [blueprints] --shapes N` counts each hull three
  ways (by rows; the old point test for every cube, still in the code; by
  rows with forced unsure pixels) and compares the cube count, the
  silhouette sum, the box and the result. 1,000 random hulls (boxes on the
  half-meter grid, where faces lie on pixel edges, turned boxes, lumpy
  ellipsoids, one to three overlapping parts, up to 150 m) and the
  Battlecrab and Vorlon blueprints: all the same. Shipgen's test suite runs
  150 of them and a generated frigate.
* Whole builds of the Battlecrab Mk2 and the Vorlon carrier at 300 and
  1,200 ft before and after: the blueprints are byte for byte the same.
* With `SHIPGEN_DEBUG=1`, `shipgen inspect` says per hull part how many
  cubes were tested one by one, and the time for the silhouettes, the views
  and the rows.

### In the code

* `AuScSilhouette3d::MakeGrid` (auscsilhouette.cpp) projects the ends and
  makes the top view's states (out, in, unsure) per x and y, and the side
  and front views' rows of bits along z. `IsProjectedInSilhouette` is split
  into `ProjectedPixel` and `IsWhite`, so both paths round the same way.
* `AuScHull::HullVolumeVoxels` ANDs the rows per column, adds them with
  `AuVoxelSet::AddRow` (a word at a time when the z numbers run on, bit by
  bit otherwise), and point-tests the unsure cubes.
* `AuScParts::HullVolumeCounted(pointTests, estimates, testUnsure)` keeps the
  old count callable, for the check.

### In the designer

The designer shapes the hull on a worker thread after each change. It now
also counts the shaped hull's volume there (`PlanHullVolume`: the hull
parts alone, turned to the game's axes, through `AuScParts::HullVolume`), and
shows it on the Hull page and under System volumes on the Build page, with
what each FTL drive and weapon bay gets when left on auto. On the Battlecrab
the count adds 0.22 s to a shaping of two minutes. It is the hull before
the doors and windows are cut and the rooms put in, so the built blueprint
can differ a little: 3,043,952 m³ shaped against 3,099,129 m³ built for the
Battlecrab, the same for the Vorlon carriers.

## Shipgen's own side (not engine code)

* [`14550db`](https://github.com/crazykristi/openshores-designer/commit/14550db):
  placing a hull door refreshed the whole design (volume included) to look
  for hull parts in the door's way. It now refreshes the parts' obstructions
  alone.
* [`783bde9`](https://github.com/crazykristi/openshores-designer/commit/783bde9):
  a model of more than a million faces is no longer tried as the hull as it
  is. A 9.3 million face model took five minutes and 12 GB to fail before
  falling back to the grid.

## Going further

* **Separable count.** Done on 14 December, above.
* **The smallest estimate first** (stop counting once the cube count passes
  the smaller of the other two). Not done: the result is `box` when the box
  is smaller than both, else the cubes when fewer than the silhouette sum,
  else the sum, so a count that reaches `box + 1` (when the box is under the
  sum) or the sum (otherwise) could stop with the same answer. But the
  silhouette sum is known only after every part's silhouettes are drawn,
  and the rows now take 0.03 s of the Battlecrab's 0.22 s. It would save
  next to nothing.
* **Changes alone.** Not done, for the same reason: a changed part needs
  its silhouettes drawn again, which is now most of the time, and a change
  that does not touch what the count reads is already free (the fingerprint).
* **The silhouettes.** These are now the cost: for each hull part, every
  door, window and room is tested for a corner inside the hull, and the
  three images are painted with QPainter. That is where a further gain
  would be.

Questions and comments: [issues](https://github.com/crazykristi/openshores-designer/issues),
or `crazykristi` on GitHub.
