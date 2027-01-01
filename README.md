# Bloodbox

3D physics in [Blood](https://github.com/anomalyco/blood): boxes, balls, rods, hulls and triangle ground; joints with springs and motors, chains, wheels; cars on tyres, ledges one jumps up through, gates, sweeps, recordings that play back to the last bit, worlds of any size, and someone who walks. On one thread or several. The design is learnt from Erin Catto's [Box3D](https://github.com/erincatto/box3d) (MIT); the code is Blood's own. Made beside [BloodOfBabylon](https://github.com/Pryme8/BloodOfBabylon), and needs nothing from it.

**This is early**: a day old. See [what is there and what is not](PARITY.md).

```blood
let w = bloodbox.World.new()
let _ = w.add(bloodbox.Solid.fixed(bloodbox.v3(0.0, -1.0, 0.0), .Box, bloodbox.v3(50.0, 1.0, 50.0)))
let crate = w.add(bloodbox.Solid.loose(bloodbox.v3(0.0, 3.0, 0.0), .Box, bloodbox.v3(0.5, 0.5, 0.5), 20.0))
w.step(1.0 / 60.0)
let p = w.place(crate)
```

Put it in your `package.blood`:

```blood
Dep { name: "bloodbox", source: .Git { url: "https://github.com/Pryme8/Bloodbox.git", branch: "main", path: "bloodbox" }, caps: [.Scheduler] }
```

On several threads, provide `std.tasks.PoolTasks` where the program begins and call `w.step_on(1.0 / 60.0, 4)`. The numbers come out the same on one thread as on eight.

## How fast

Milliseconds a step, lower is better; the quickest of three runs, the two engines taking turns, on a Ryzen 9 5900X without sleeping. The scenes are those of Box3D's own benchmark (commit 804557e, Visual Studio 2022, Release, AVX2). Another program was using about five of the twelve cores at the time, so take these as a comparison and not as the best either can do.

| | Threads | Bloodbox | Box3D |
|---|---|---|---|
| Large pyramid: 5,050 boxes, 14,950 contacts | 1 | 7.6 | 7.2 |
| | 4 | 2.6 | 2.4 |
| | 8 | 2.1 | 2.6 |
| Many pyramids: 10,780 boxes, 28,420 contacts | 1 | 17.2 | 17.5 |
| | 4 | 6.1 | 7.3 |
| | 8 | 4.5 | 5.1 |
| Joint grid: 10,000 balls, 19,800 joints | 1 | 6.9 | 20.0 |
| | 4 | 3.2 | 7.9 |
| | 8 | 2.2 | 4.8 |
| Junkyard: 10,584 rocks stirred by a drum | 1 | 41.5 | 39.4 |
| | 8 | 7.1 | 7.6 |

So about level on piles, and two to three times as fast with plain ball joints, which are solved eight at a time here; joints with limits, springs or motors are not. The junkyard on one thread was run once. The joints, and the junkyard on eight threads, were run on later builds than the rest. Box3D's other scenes have not been compared.

`blood build race.main --release -o build/race.exe`, then `build/race.exe 8 large`, for the figures; `blood test --release` for the tests.

## How it works

Four small steps to a picture, with soft contacts that push overlapping things apart and a second pass that takes that push out of their speed again. Contacts are coloured so that those of one colour share no body, and then solved eight at a time. Where two things hardly move against each other, the places where they touch are kept instead of worked out anew. Groups at rest cost nothing.

## Licence

MIT, see [LICENSE](LICENSE), which also holds Box3D's.
