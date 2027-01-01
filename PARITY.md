# Bloodbox beside Box3D

What Box3D (commit 804557e) does, and how much of it is here. Names differ: Bloodbox is written the way Blood is.

| Box3D | Here | |
|---|---|---|
| Bodies: static, kinematic, dynamic | yes | `Solid.fixed`, `World.carry`, `Solid.loose` |
| Several shapes to a body | yes | `World.part`; weight and balance come from all of them |
| Spheres, capsules, boxes | yes | `.Ball`, `.Rod`, `.Box` |
| Convex hulls | yes | `Hull.round`, up to 32 corners |
| Meshes | yes | `Mesh.new`, felt from the front; seams in a floor are not felt |
| Height fields | yes | `Mesh.hills`, `Mesh.hole`: stay heights, 6 bytes each, and are triangles only where something comes near |
| Compounds | in part | as several shapes of a body |
| Soft contacts, sub-steps, relaxing, warm starting | yes | |
| Central friction, twist friction, rolling resistance, surface speed | yes | `grip`, `roll`, `belt` |
| Friction and restitution by material, callbacks, pre-solve | in part | `World.blend` picks one of four ways to mix grip; `one_way` for ledges; `asks` with `World.judge` for your own rule. No materials by triangle, no mixing function of your own |
| Restitution | yes | `Solid.spring` |
| Graph colouring, eight wide | yes | |
| Contacts kept while little moves | yes | |
| Worker threads | yes | `World.step_on`; the same numbers on any count |
| Islands and sleeping | yes | |
| Continuous collision, bullets | in part | contacts are made ready as far ahead as a thing will go in a step, tested to 390 m/s; blades that whirl are looked ahead for too, tested to 45 radians a second |
| Filters | yes | `layer`, `meets`, `kin` |
| Sensors, begin and end events | yes | `sense`, `tells`, `World.met`, `World.left` |
| Hit events | yes | `World.blows` |
| Distance joint | yes | `.Rope`, with `hertz` a spring |
| Revolute joint | yes | `.Hinge`: limits, motor, spring |
| Spherical joint | in part | `.Ball`, `World.shoulder`: cone, twist limits, friction, spring; its motor is `.Motor` beside it. Plain ones are solved eight at a time |
| Weld joint | yes | `.Hold`, with `hertz` it gives |
| Prismatic joint | yes | `.Slide`: limits, motor, spring |
| Wheel joint | yes | `World.wheel`, `World.steer` |
| Parallel joint | yes | `.Upright` |
| Motor joint | yes | `.Motor`: speed and spin, each with a most; `World.grab` draws a place to another |
| Motion lock joint | yes | `.Lock`, `World.flatten` |
| Mover and pogo joints | in part | `World.hover`, worked out once a step and not as a joint |
| Tire joint | in part | `Tyre`: spring, grip along and across, drive, brake, steering; worked out once a step, without rolling resistance or a bump stop |
| Joints that break | yes | `Tether.breaks` |
| Ray cast, shape cast, overlap | yes | `World.first`, `World.sweep`, `World.within` |
| Character mover | yes | `World.walk`, with steps |
| Explosions, wind, buoyancy | yes | `World.burst`, `World.wind`, `World.water`; simpler than Box3D's |
| Changing bodies and shapes | yes | `World.pin`, `World.free`, `World.hide`, `World.show`, `World.resize`, `World.drop_part`, `World.set_layers`, `World.set_surface`; `steady`, `naps`, `tag` |
| Contact data, closest point | yes | `World.pressed`, `World.nearest` |
| Recording and replay | in part | `Tape` keeps where everything was, for playing back; it does not record the calls. `World.sum` tells whether two worlds are the same |
| Debug drawing | yes | `World.strokes` gives lines |
| Worlds larger than single precision allows | in part | `World.shift` brings what is looked at back to the middle; places are single precision |
