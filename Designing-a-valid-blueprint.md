# Designing a valid blueprint

What a ship, station, fighter or building needs to work in the game. AI assistants read the same text with the `design_rules` tool.


## Every ship

- A Bridge room: the helm (and the command and navigator stations) go there. The build puts the template's stations in by itself; place them by hand only to choose where.
- An Engine Room: the engineer's station, and the maintenance consoles (service panels), which go only into an engine room, on a stretch of wall with no door or window. A ship without an engine room gets none.
- Room types decide the other stations: Sick Bay gets the medic, Transporter Room the transporter, Sensor Room the sensors, Shield Room the shields, Weapon Bay the fire control.
- Berths: at least one crew berth for every crew station, or those stations may stay empty. A troop berth for every turret or guard post. A captain berth (for your avatar) and an officer berth on ships that need them. With no berths at all the game says nothing, but no one can live aboard. Cabins (Crew Cabin, Officer Cabin, Stateroom, Barracks) hold the berths.
- A way in: at least one hull door. A door above the ground gets a way down (a ramp where one fits, else a ladder); choose "none" only for a docking door.
- A way round for the crew: they walk and climb ladders and stairs, and never ride a turbo lift. Every deck needs ladders or stairs to the rest of the ship as well as a lift stop, and a room drawn in separate pieces on one deck needs its own way in for each piece. A zero-G shaft needs a ladder in it. The build warns about rooms the crew cannot reach.

## Hull volume

- The build sizes the systems from the hull: power plant, maneuver drive, fuel, armor, shields, sensors, life support and a capacitor big enough for a minute of the idle power. The structure (skeleton) takes the rest.
- Every ship gets a cargo hold of at least 2 % of the hull. FTL drives and weapon bays take volume of their own.
- System volumes can be set by hand (Build page, Expected stats tab; `systemVolumes` in set_settings); the structure makes up the difference. Since 0.4.1-preview-4 that includes each FTL drive and weapon bay:
  - "Each FTL drive" and "Each weapon bay" set them all;
  - every fire control station placed by hand has a row for its own weapon bay, and every engineer station placed by hand a row for its own FTL drive (`volume` in add_station). "As each" there takes the value of the row for all of them.

  A weapon bay made bigger also makes the capacitor big enough to fire it once, unless the capacitor is set by hand.
- Small craft without an engineer station keep their power plant and drive under 100 cubic meters, so the game's power warnings stay away.
- Expected stats (Build page; expected_stats) show the game's own report for a chosen quality. They are a guide: check the design in the game before building it.

## Limits the game sets

- A blueprint may use at most 28,000,000 bytes of the game's memory (shipgen inspect shows the use). Hull faces, rooms and big textures count most.
- Too big for the ground build size limit: the ship must be built in space.
- The hull must be one closed surface. 5,000 faces is the default budget; the engine copes with about 15,000.
- The plan grid is at most 400 cells a side (about 610 m at 5 ft cells).

Space stations: built in space, no FTL drive.

Fighters (experimental): a Bridge as the cockpit with the pilot's seat, a hull door on its side, and a canopy (windows or ceiling windows that follow the hull). No FTL drive.

## Buildings

- Draw the building's site (an area kind): the game's build plot. Generated parking goes inside it; anything outside it stops the build.
- The industry and template decide the stations and volumes. A military weapons base gets a fire control station for every weapon bay; a shield base gets its shields and a shield station.
- Parks are ground only; platforms have no rooms and get a build zone.

