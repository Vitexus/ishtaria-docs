0022 – Interiors behind load doors
==================================

:Status: Proposed; accepted by the project owner as a plan (13 Nov 2026), protocol part implemented in the working tree, engine and client planned
:Date: 2026-11-13

Context
-------

ADR 0012 gave datadisks buildings of their own, but only from outside: "there are no doors, interiors or destruction".
Sleeping residents walk to a door and vanish. The project owner asked for interiors that are walked like those of
Skyrim: a door, a short loading fade, a room of its own.

Decision
--------

* An **interior** is a **cell**: a separate coordinate space with its own floor, walls, light and music. It is not
  part of the cube-sphere, has no sky, sun or weather, and its up is +Y.
* Doors are **paired**: an outside door (``structure.door`` or a ``buildings`` item's ``door``) and an inside door
  (``interiors[].doors``) name each other in ``to``; the loader refuses a door that is not named back. A door may
  lead from one interior to another. A character arrives 1 m in front of the door it came through.
* Interiors are **shared**: everyone inside the same interior meets there; nobody outside sees them (players, NPCs,
  chat and events are filtered by cell). Per-player instances are left for player houses.
* The **server decides**: ``POST /players/me/door/use`` names only the door; the server checks the range (3 m), the
  door's ``requires`` condition (a key, a flag, a quest stage) and moves the character in one transaction. The client
  never sends a destination.
* A character is in **exactly one cell**, stored by the server together with the exterior position it returns to.
  Death inside is a death at that exterior position; portals and federation travel tickets work only outside.
* Interior walking uses the swept capsule against the interior's collision mesh as ADR 0012 does outside (step up
  to 0.7 m, stairs to about 45 degrees), with no swimming, vehicles or road pace.
* The format is in ``datadisk.schema.json`` (``interiors``, ``door``, ``npcs[].interior``) and
  ``DATADISK-SPEC.md``; ``validate_datadisk.py`` checks door pairs, models, music and text keys.

Consequences
------------

* A migration adds the character's cell and return position (planned ``0075_interiors.sql``); old clients are
  protected by an ``interiors`` capability announced in ``GET /world``.
* Generated settlements have no interiors yet; only datadisk buildings do.
* Interior models count towards the same 4 MiB limit as other models.

Status of the work
------------------

Protocol (schema, validator, examples) and the tutorial datadisk's Guest House (outside door, two rooms, a locked door, an
innkeeper inside, a quest, English and Czech) are done and validate; the tutorial models are plain boxes. The server (migration, loader, interior movement, door endpoint,
cell filtering), the client (cell loading, lights, camera, prompt) are not
yet implemented; this page is to be updated as they land.
