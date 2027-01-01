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
| Compounds | yes | as several shapes of a body; for one that stands still, each is in the tree by itself |
| Soft contacts, sub-steps, relaxing, warm starting | yes | |
| Central friction, twist friction, rolling resistance, surface speed | yes | `grip`, `roll`, `belt` |
| Friction and restitution by material, callbacks, pre-solve | yes | `World.skin` for bodies and single triangles (`Mesh.paint`), up to 255; `World.mix` takes your own rule, asked once for each two skins and not in the solver; `World.blend`, `one_way`, `asks` with `World.judge` |
| Restitution | yes | `Solid.spring` |
| Graph colouring, eight wide | yes | |
| Contacts kept while little moves | yes | |
| Worker threads | yes | `World.step_on`; the same numbers on any count |
| Islands and sleeping | yes | |
| Continuous collision, bullets | yes | contacts are made ready as far ahead as a thing will go or whirl in a step; tested to 390 m/s, and to 45 radians a second, where a step's turn is capped at an eighth as in Box3D |
| Filters | yes | `layer`, `meets`, `kin` |
| Sensors, begin and end events | yes | `sense`, `tells`, `World.met`, `World.left` |
| Hit events | yes | `World.blows` |
| Distance joint | yes | `.Rope`, with `hertz` a spring |
| Revolute joint | yes | `.Hinge`: limits, motor, spring |
| Spherical joint | yes | `.Ball`, `World.shoulder`: cone, twist limits, friction, motor (`whirl`), spring to a pose. Plain ones are solved eight at a time |
| Weld joint | yes | `.Hold`, with `hertz` it gives |
| Prismatic joint | yes | `.Slide`: limits, motor, spring |
| Wheel joint | yes | `World.wheel`, `World.steer` |
| Parallel joint | yes | `.Upright` |
| Motor joint | yes | `.Motor`: speed and spin, each with a most; `World.grab` draws a place to another |
| Motion lock joint | yes | `.Lock`, `World.flatten` |
| Mover and pogo joints | yes | `World.hover`, solved in the small steps |
| Tire joint | yes | `Tyre`: spring, bump stop, most force, damping each way, grip along and across, rolling resistance, drive, brake, steering; solved in the small steps |
| Joints that break | yes | `Tether.breaks` |
| Ray cast, shape cast, overlap | yes | `World.first`, `World.sweep`, `World.within` |
| Character mover | yes | `World.walk`, with steps |
| Explosions, wind, buoyancy | yes | `World.burst`, `World.wind`, `World.water`; simpler than Box3D's |
| Changing bodies and shapes | yes | `World.pin`, `World.free`, `World.hide`, `World.show`, `World.resize`, `World.drop_part`, `World.set_layers`, `World.set_surface`; `steady`, `naps`, `tag` |
| Contact data, closest point | yes | `World.pressed`, `World.nearest` |
| Recording and replay | yes | `World.film_begin` writes down every call, `Showing` goes through them again and says if the world strayed; the same to the last bit, on any count of threads. `Tape` keeps the last seconds for playing back |
| Debug drawing | yes | `World.strokes` gives lines |
| Worlds larger than single precision allows | yes | places are double precision, always; what you give and get is counted from `World.origin`, which may be moved at any time. Tested 1,200 km out |
