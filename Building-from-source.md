# Building from source

## Building

The tool needs a C++ compiler and Qt 5 (Core, Gui, Widgets, Network, Sql and
OpenGL headers). It builds the headless part of the Shores of Hazeron engine
from source: `AuUtil`, `AuMath`, `AuGL`, `AuGlobal` and `AuData`. The game
client, the servers and the database are **not** needed.

```bash
./build.sh            # build everything
./build.sh clean      # remove the build directory
./build.sh -j8        # build with 8 parallel jobs
```

`build.sh` downloads the engine into `third_party/soh` if it is not there yet
and writes the command line tool, the graphical tool and the mesh tool to
`build/bin/`.

**Optional libraries**, found with pkg-config when they are installed:
Assimp (more 3D model formats) and Manifold 3 (`manifold-devel`,
`libmanifold-dev`) for *joined* model hulls. Without Manifold, a joined hull
is built as separate parts instead. The release containers build Manifold and
its Clipper2 dependency themselves and ship their licences.

The toolchain used on this machine lives in `~/.local/hazeron-toolchain`; set
`TOOLCHAIN` to point somewhere else if needed. The Qt headers, `moc` and a
C++ compiler are all that is required — nothing needs to be installed system
wide.

### Windows

The graphical tool and the mesh tool build on Windows with MSYS2, MinGW-w64
and Qt 5. The same `build.sh` detects the MSYS2 shell and writes
`build-windows/bin/*.exe`; a separate deployment script copies the Qt,
OpenAL and MinGW DLLs into a folder that can be moved to another PC.

`build-windows.ps1` runs `build.sh` from PowerShell, and
`deploy-windows.sh` collects the DLLs.

### macOS

Since 0.3.5-alpha (a contribution from yamamushi, pull request #1) the
tools build natively on macOS with Apple's `clang++` and Qt 5 from
Homebrew:

```bash
brew install qt@5
./build.sh          # build/bin/shipgen, shipgen-gui, shipgen-designer, ...
./test.sh           # the GUI tests run natively (Cocoa), no X server needed
```

`build.sh` finds Qt through `$(brew --prefix qt@5)/bin/qmake` (set `QMAKE`
to use another one) and refuses Qt 6. The designer asks for a desktop
OpenGL 3.3 context, as on Windows.

`packaging/build-macos-app.sh` packs that build as
`build/shipgen-designer-<version>-macos-<arm64|x86_64>.dmg`, with Qt inside the
app. `.github/workflows/macos.yml` does this on GitHub's Macs, for Apple and
Intel processors, and adds the dmg to the release.
The app is signed ad hoc, not by a paid Apple Developer account, so macOS asks
the first time it is opened (`packaging/macos-readme.txt`).

---

## Release: the AppImage

Releases are an AppImage of the triangle designer that also holds
`shipgen-gui` and the command line:

```
./build.sh && ./package-appimage.sh      # build/shipgen-designer-<version>-x86_64.AppImage
./shipgen-designer-0.3.9-x86_64.AppImage                # the triangle designer
./shipgen-designer-0.3.9-x86_64.AppImage gui            # shipgen-gui
./shipgen-designer-0.3.9-x86_64.AppImage shipgen <command> ...
```

The version is in `src/version.h`.
It bundles Qt 5 with its X11 and Wayland plugins, OpenAL, Assimp and the
other libraries, but not the C library, the OpenGL drivers, X11/xcb, the
Wayland libraries or the font libraries, which come from the system (the
AppImage project's rules; Mesa's OpenGL driver needs a Wayland library as new
as itself). When one of those is missing, the AppImage says which before it
starts, with where to report it, and lets the user go on at their own risk
(`SHIPGEN_SKIP_CHECK=1` skips the check). The programs themselves warn on
start when the 3D view will not work (no OpenGL 3.3). It
runs on systems with a glibc at least as new as the one it was built on,
so the release is built on Ubuntu 22.04 in a container:
`packaging/build-appimage-portable.sh` (glibc 2.35 and newer). For
Windows, `packaging/build-windows-cross.sh` cross-builds a zip of the
programs on Linux. The script
downloads `appimagetool` into `build/tools/` the first time;
`APPDIR_ONLY=1 ./package-appimage.sh` makes only the folder
`build/AppDir`, which runs as `build/AppDir/AppRun`.

## Testing

```bash
./test.sh
```

Runs the generator over every template and every hull it can find and checks
each design it produces with the engine's report. Every generated design is
also run through `shipgen audit`, which checks that the hull is a closed solid
and every room box is genuinely inside it. The suite inspects every generated
ship for rooms outside the hull, rooms that share space, and doors without the
voids that make them open; paints a single hull and a model in parts and checks
the texture coordinates; and starts both graphical tools, drawing the 3D
preview under Xvfb when it is available. It also builds designer plans
(doors, windows, ladders, stairs, ramps, bay doors, joined windows, the
sloped hull) and checks the results. A last run on this machine passed 372
checks over 126 blueprints with no errors (373 at 0.3.1-alpha).

---

## Layout of the source

```
src/shipgen.h     the brief, the room and station model
src/brief.cpp     templates, brief parsing and writing
src/generate.h    the hull analysis and the layout generator interface
src/generate.cpp  hull analysis, room placement, doors, part building, validation
src/paint.h       the painting options and the public paint API
src/paint.cpp     texture loading, colour tiles, palette slots, UV projection
src/logging.h     the shared message handler
src/logging.cpp   drops the engine's non-applicable obstruction warning
src/base.h        the primitive base shapes
src/base.cpp      closed rectangle, circle and hexagon solids
src/building.h    the building brief and the building generator interface
src/building.cpp  building templates, the building generator, the industry
                  table and the building validation
src/interior.*    rooms, doors, doorway and hull voids, ladders, walk paths
src/sohfile.*     reading blueprints from newer game builds
src/triplan.*     the designer's triangle plan
src/planbuild.*   a triangle plan into a blueprint
src/decal.*       images laid onto the hull (the game's Decal part)
src/windowleak.*  covers the hull seen from inside through windows
src/audit.*       the exact solid and containment tests
src/mesh.*, src/shape.*, src/names.*   models, shapes, the game's names
src/main.cpp      the command line interface
src/gui/          the graphical tool
    mainwindow.*    the main window, the docks and the file list
    wizard.*        the generation wizard and its pages
    preview.*       the 3D preview (also used by the mesh tool and the designer)
src/meshapp/      the mesh tool
src/designer/     the triangle designer
src/version.h     the release version (SHIPGEN_VERSION)
tests/*.cpp       small probe programs (build_probe.sh builds one): how the
                  engine's primitives behave, part vertices and normals,
                  points inside a hull
build.sh          builds the engine libraries, the CLI and the three Qt tools
package-appimage.sh  packs the designer, shipgen-gui and the CLI into an AppImage
packaging/        the AppImage's icon
RELEASE_NOTES.md  the notes of the current release
build-windows.ps1 convenience wrapper that runs build.sh in MSYS2
deploy-windows.sh collects the Qt/OpenAL/MinGW DLLs for a Windows folder
test.sh           runs the generator over a matrix of templates and hulls
```
