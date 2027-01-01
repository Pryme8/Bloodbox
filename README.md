# Bloodbox

3D physics in [Blood](https://github.com/anomalyco/blood): boxes, balls and rods that fall, pile up, knock into each other and come to rest, joined by ropes, hinges and chains. The design is learnt from Erin Catto's [Box3D](https://github.com/erincatto/box3d) (MIT); the code is Blood's own. Made beside [BloodOfBabylon](https://github.com/Pryme8/BloodOfBabylon), and needs nothing from it.

**This is early.** It is hours old. See [what is there and what is not](PARITY.md).

```blood
let w = bloodbox.World.new()
let _ = w.add(bloodbox.Solid.fixed(bloodbox.v3(0.0, -1.0, 0.0), .Box, bloodbox.v3(50.0, 1.0, 50.0)))
let crate = w.add(bloodbox.Solid.loose(bloodbox.v3(0.0, 3.0, 0.0), .Box, bloodbox.v3(0.5, 0.5, 0.5), 20.0))
w.step(1.0 / 60.0)
let p = w.place(crate)
```

Put it in your `package.blood`:

```blood
Dep { name: "bloodbox", source: .Git { url: "https://github.com/Pryme8/Bloodbox.git", branch: "main", path: "bloodbox" } }
```

## How fast

Milliseconds a step, one thread, Ryzen 9 5900X, no sleeping. The scenes are those of Box3D's own benchmark, which was built with Visual Studio 2022, Release, AVX2.

| | bodies | contacts | Bloodbox | Box3D |
|---|---|---|---|---|
| Large pyramid | 5,050 | 14,950 | 6.3 | 6.8 to 8.4 |
| Many pyramids | 10,780 | 28,420 | 15.9 | 18.1 to 19.2 |

Box3D also runs on many threads (1.8 ms for the large pyramid on six). Bloodbox does not yet, so there it is far behind.

`blood build race.main --release -o build/race.exe`, then run it, for the figures; `blood test --release` for the tests.

## How it works

Four small steps to a picture, with soft contacts that push overlapping things apart and a second pass that takes that push out of their speed again. Contacts are coloured so that those of one colour share no body, and then solved eight at a time. Where two things hardly move against each other, the places where they touch are kept instead of worked out anew. Groups at rest cost nothing.

## Licence

MIT, see [LICENSE](LICENSE), which also holds Box3D's.
