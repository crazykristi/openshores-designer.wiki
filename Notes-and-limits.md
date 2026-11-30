# Notes and limits

## Notes and limits

* The engine stores a design as a binary blob: a byte of file type, a byte of
  version and then a zlib compressed, XOR encrypted `QDataStream`. There is no
  text format, so `shipgen` speaks that format directly.
* Textures are limited by the engine to **256 × 256** pixels, and the design
  palette has **14 user slots** (the material slot in the middle belongs to the
  engine). Each texture counts its full unpacked size (256 KB at 256 × 256)
  toward the size limit below. The tool puts images in the user slots and gives the hull faces the
  matching slot and coordinates. See [Painting a model](Command-line#painting-a-model).
* **The game's size limit** is measured on the unpacked blueprint: 28 MB for
  ships and stations, 14 MB for buildings. A build at 90 % or more of it
  warns and says what takes the room (the hull, walkways, decals, the rest).
  Fewer faces help most: angular hulls are merged into big faces, and roof
  walkways are only made on roofs people can reach.
* **Experimental in 0.3.9:** walkways outside and outdoor stairs, space
  vehicle launchers (the build warns when the launcher's room has no door the
  way it launches) and recovery runways. Please report what does not work in
  the game.
* **3ds**, **stl** and **obj** models can be imported, and, when the program
  was built with the Assimp library (build.sh finds it with pkg-config and
  says so; `dnf install assimp-devel`, `apt install libassimp-dev`,
  `brew install assimp`, MSYS2 `mingw-w64-x86_64-assimp`), **FBX**, **glTF**
  (gltf, glb), **Collada** (dae), **PLY**, blend, lwo, x3d, off and ac too.
  A model in parts is put together the way its file places them. FBX and
  glTF models usually have y up: tick *y is up* (`--y-up`). The mesh tool reads the
  texture coordinates of an obj file and writes them back out; the blueprint
  importer keeps its own coordinates until the painter replaces them.
* Room sizes are scaled down automatically when the hull is too small, and
  rooms are moved around inside the hull until every sampled corner, edge and
  face is inside **one** hull part. Rooms that cannot be made to fit, or that
  would overlap another room, are moved or left out and reported. The test
  suite checks every generated ship for rooms outside the hull and for rooms
  that share space.
* **`shipgen audit` is the exact check.** It builds a closed triangle solid
  for each hull part and tests each room box against it, rather than measuring
  a silhouette. `shipgen inspect` prints the same exact room-fit lines, the
  solidity of each hull part, rooms outside the hull, rooms that could not be
  checked, and rooms without a door. A hull must be a **closed solid** to be
  used as a volume. An open or non-manifold source design is refused; pass
  `--allow-open-hull` to try `SolidifyMesh()` and fall back to the silhouette
  with a warning, which is not verified the same way.
* A generated spacecraft gets doors between rooms that share a wall (enough
  of them to join every room to every other), and one hull door. Each room
  has a constant room void; each door gets a small doorway void of its own,
  tied to its open state, and a hull door a hull void as well. A room's own
  void is never tied to a door: the engine treats a tied void as one that
  comes and goes with the door, so the room would only exist while the door
  was open. Blueprints generated before 30 October 2026 have exactly that
  fault; generate them again. The
  building generator adds its entrance door the same way. `shipgen inspect` lists every
  door and the voids associated with it, so an unassociated door is easy to
  spot. On a deep hull the layout stays in the horizontal band with the most
  solid interior, and each room is snapped flush to a neighbour, so tall and
  narrow hulls still get connected rooms.
* The 3D preview needs OpenGL 3.3. Without it the rest of the graphical tool
  still works, it just cannot show the model. The preview draws the palette
  textures; a face with no texture coordinates is drawn without one.
* The room and station pickers only offer the names the game itself uses. The
  spacecraft room names come straight from the engine's own room type list, so
  they always match.
* Crew walk paths go from each room's middle to its doorway, through the
  doorway (only while the door is open), and on to the next room's middle.

---

