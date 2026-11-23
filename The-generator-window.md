# The generator window

## The graphical tool

`build/bin/shipgen-gui` has a main window with the source files on the left,
a 3D preview in the middle, the validation report on the right and a list of
the parts in the blueprint along the bottom. *Generate* opens the wizard:

* **Hull** - the ship model, or an existing blueprint to take the hull from,
  the scale and how much to simplify the model, and the **Paint** panel for
  textures or colours.
* **Purpose** - the type of ship, its name, its crew and a description.
* **Rooms** - a table of the rooms it has to have, with their sizes in feet.
* **Stations** - the stations that have to be staffed and which room they
  belong in.
* **Crew and systems** - the accommodation and the hull volume per system.
* **Layout** - which layouts to produce and how thick the walls and decks are.

The same wizard with different pages makes a building blueprint.

The preview draws the hull and the site see through so that the interior can
be seen, and it shows the palette textures on the hull. Drag to turn the
model, use the wheel to zoom.

The model is picked with a **list**, not a single box. A model is often in more
than one file — the Aetherite is in three — so the picker takes several files
at once and keeps them in a list, and any of them can be taken away again
with **Remove**, or all of them with **Clear**. The list of models is shown in
the Project panel on the left, one row for each file.

