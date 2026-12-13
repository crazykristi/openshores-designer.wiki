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
in a tenth of the memory. **The result is the same, to the cubic meter.** This
page explains how the count works, where the time went, what was changed and
why the result cannot differ. The changes are small, apply to the engine
alone, and could go into OpenShores as they are.

## Results

One full count (`shipgen inspect` on the blueprint, the count timed alone):

| Ship | Before | After | Memory before → after | Volume (both) |
|---|---:|---:|---|---:|
| Battlecrab Mk2: 1,600 m long, 118 decks | **119.5 s** | **7.8 s** | 927 MB → 82 MB | 3,099,129 m³ |
| Vorlon carrier at 1,200 ft | 1.19 s | 0.18 s | 110 MB → 56 MB | 396,100 m³ |
| Vorlon carrier at 300 ft | 0.056 s | 0.051 s | same | 7,880 m³ |

Small ships do not change; the gain grows with the ship's size, as the cost did.

A full Shipgen build of the Battlecrab Mk2 asks for the volume many times
(after each hull door, when allotting volume, when checking the design and
the FTL drive). The whole build went **from 1,451 s to 151 s**, and the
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

On a ship 1,600 × 786 × 360 m, that is about **450 million cubes** to test,
and about **200 million** of them are inside all three images. (Three
outlines enclose more than the hull itself, which is why the smallest of the
three numbers is taken.)

## Where the time went

1. **Three matrices built for every cube.** `IsInside` builds the three view
   matrices again for every point it is asked about: translations and
   rotations, with sines and cosines. `IsPointInSilhouette` then builds a
   projection matrix and multiplies the two. That is done 450 million times,
   with the same matrices every time.
2. **One `QMap` entry per cube.** Every cube found inside became a node in
   a balanced tree, keyed by three doubles: 200 million allocations,
   lookups and frees. Lookups are O(log n), with cache misses at every step.
3. **Counted again and again.** `AuScDesign::RefreshObstructionsCache()`
   always counts the volume again (`CalcHullVolume`), even when nothing that
   affects it has changed. A tool that refreshes after every change pays the
   full count each time. (Shipgen did so after each hull door; that call is
   fixed on Shipgen's side, see the end.)

## The changes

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

The count could become nearly instant, and could follow edits as they happen:

* **Separable count.** A cube is inside when its pixel is white in all three
  images. The top view depends on x and y only, the side view on x and z,
  and the front view on y and z. For each white pixel of the top view, the
  cubes inside are then the z values white in both the side view's column
  at x and the front view's column at y. That is one AND of two bit rows and
  a popcount: a few million word operations for the Battlecrab Mk2 instead
  of 450 million point tests. One subtlety: the rotations by π/2 are not
  exact in floating point (cos(π/2) is about 6e-17), so in theory a far
  coordinate can move a projection across a rounding boundary. A cube whose
  projection lies that close to a pixel edge would need the full test, to
  keep the result exact.
* **Changes alone.** When one part changes, only the pixels that change in
  its three images can change the count: the columns, rows and layers under
  those pixels. Keeping each part's images and cubes, a change of a room or
  door inside the hull (which rarely changes a silhouette at all) costs
  next to nothing, and a change of the hull costs as much as the area it
  changes.

Questions and comments: [issues](https://github.com/crazykristi/openshores-designer/issues),
or `crazykristi` on GitHub.
