Server
======

The server (``ishtaria-server``, AGPL-3.0) is authoritative: clients send
intentions, the server decides outcomes.

Interiors (**planned**)
-----------------------

A datadisk room is a cell of its own, not an H3 cell of the planet. The server will keep a character's cell, walk it with the
swept capsule against the room's collision mesh, filter players, characters and chat by cell and move a character through a
door in one transaction (``POST /players/me/door/use``, range 3 m, lock checked by the server). See
:doc:`../decisions/0022-interiors`.

Sharding by cells
-----------------

The planet surface is divided into H3 cells. A *simulation node* owns a set
of cells. Empty cells run in an economy mode; busy cells can be split across
more nodes. When an entity crosses a cell boundary owned by another node,
it is handed over through NATS.

A small world runs everything in one process. Sharding is an operator
choice, not a requirement.

Tick rates
----------

* Active zone around players: 20–60 Hz, full physics.
* Surroundings: a few Hz, simplified entities, no physics.
* Rest of the planet: aggregate models, minutes to hours of game time per
  step. See :doc:`simulation`.

Process layout
--------------

* ``ishtaria-server`` – gateway, simulation, federation endpoint.
* systemd unit ``ishtaria-server.service`` running as user ``ishtaria``.
* Configuration in ``/etc/ishtaria/server.toml``,
  state in ``/var/lib/ishtaria``.
