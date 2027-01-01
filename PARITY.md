# Bloodbox beside Box3D

What Box3D (commit 804557e) does, and how much of it is here. Names differ: Bloodbox is written the way Blood is.

| Box3D | Here | |
|---|---|---|
| Bodies: static, kinematic, dynamic | yes | `Solid.fixed`, `World.carry`, `Solid.loose` |
| Several shapes to a body | yes | `World.part`; weight and balance come from all of them |
| Spheres, capsules, boxes | yes | `.Ball`, `.Rod`, `.Box` |
| Convex hulls | yes | `Hull.round`, up to 32 corners |
| Meshes | yes | `Mesh.new`, felt from the front; seams in a floor are not felt |
| Height fields | in part | `Mesh.hills` makes triangles of them, which takes more memory |
| Compounds | in part | as several shapes of a body |
| Soft contacts, sub-steps, relaxing, warm starting | yes | |
| Central friction, twist friction, rolling resistance, surface speed | yes | `grip`, `roll`, `belt` |
| Friction and restitution by material, callbacks, pre-solve | not yet | the two bodies' own are combined |
| Restitution | yes | `Solid.spring` |
| Graph colouring, eight wide | yes | |
| Contacts kept while little moves | yes | |
| Worker threads | yes | `World.step_on`; the same numbers on any count |
| Islands and sleeping | yes | |
| Continuous collision, bullets | in part | contacts are made ready as far ahead as a thing will go in a step, tested to 390 m/s; what only turns fast is not swept |
| Filters | yes | `layer`, `meets`, `kin` |
| Sensors, begin and end events | yes | `sense`, `tells`, `World.met`, `World.left` |
| Hit events | yes | `World.blows` |
| Distance joint | yes | `.Rope`, with `hertz` a spring |
| Revolute joint | yes | `.Hinge`: limits, motor, spring |
| Spherical joint | in part | `.Ball`: cone, friction, spring; no twist limit |
| Weld joint | yes | `.Hold`, with `hertz` it gives |
| Prismatic joint | yes | `.Slide`: limits, motor, spring |
| Wheel joint | yes | `World.wheel`, `World.steer` |
| Parallel joint | yes | `.Upright` |
| Motor joint | in part | `World.grab` draws a place to another |
| Mover, pogo, tire, motion lock joints | not yet | |
| Joints that break | yes | `Tether.breaks` |
| Ray cast, shape cast, overlap | yes | `World.first`, `World.sweep`, `World.within` |
| Character mover | yes | `World.walk`, with steps |
| Explosions, wind, buoyancy | yes | `World.burst`, `World.wind`, `World.water`; simpler than Box3D's |
| Recording and replay, debug drawing | not yet | |
| Worlds larger than single precision allows | not yet | |
