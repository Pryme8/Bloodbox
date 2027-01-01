# Bloodbox beside Box3D

What Box3D (commit 804557e) does, and how much of it is here. Names differ: Bloodbox is written the way Blood is.

| Box3D | Here | |
|---|---|---|
| Bodies: static, kinematic, dynamic | yes | `Solid.fixed`, `World.carry`, `Solid.loose` |
| Several shapes to a body | in part | `World.part`; weight and balance are those of the first |
| Spheres, capsules, boxes | yes | `.Ball`, `.Rod`, `.Box` |
| Convex hulls | not yet | |
| Meshes, height fields, compounds | not yet | |
| Soft contacts, sub-steps, relaxing, warm starting | yes | |
| Central friction, twist friction | yes | |
| Rolling resistance, surface speed | not yet | |
| Restitution | yes | `Solid.spring` |
| Graph colouring, eight wide | yes | |
| Contacts kept while little moves | yes | |
| Worker threads | not yet | |
| Islands and sleeping | yes | |
| Continuous collision, bullets | not yet | |
| Filters | yes | `layer`, `meets`, `kin` |
| Sensors, begin and end events | not yet | |
| Hit events | yes | `World.blows` |
| Distance joint | in part | `.Rope`; no spring or motor |
| Revolute joint | in part | `.Hinge` with limits and motor; no spring |
| Spherical joint | in part | `.Ball` with a cone; no twist limit, motor or spring |
| Weld joint | in part | `.Hold`; always firm |
| Prismatic, wheel, motor, mover, parallel, pogo, tire, motion lock joints | not yet | |
| Joints that break | yes | `Tether.breaks` |
| Ray cast | yes | `World.first` |
| Shape cast, overlap, closest point, character mover | not yet | |
| Explosions | yes | `World.burst` |
| Wind, buoyancy | not yet | |
| Recording and replay, debug drawing | not yet | |

Known fault: a very heavy thing on a chain of very light links pulls the links visibly apart while it swings. Its test fails.
