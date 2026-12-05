# Chisels and Bits for Minecraft 26.2

This port brings the controls and UI of Chisels & Bits from Minecraft 1.12.2 to Minecraft Java Edition 26.2 on Fabric and NeoForge. It aims to retain the familiar, stable 1.12.2 experience while fixing bugs and usability issues encountered in newer versions. The port restores missing chisel key bindings in Controls, fixes radial menu flicker while holding the mode key, and stops item names from growing each time they are displayed. [Key binding fix](https://github.com/westernbear/ChiselsAndBits/pull/3) · [Radial menu fix](https://github.com/westernbear/ChiselsAndBits/pull/4) · [Item name fix](https://github.com/westernbear/ChiselsAndBits/pull/11)

Carve blocks on a 16 × 16 × 16 grid and reuse the bits to make custom trim, inlays, and other microblock details.

AlgorithmX2 created the original Chisels & Bits mod. [Original 1.12.2 release on CurseForge](https://www.curseforge.com/minecraft/mc-mods/chisels-bits/files/2720655) · [Original 1.12 source branch](https://github.com/ChiselsAndBits/Chisels-and-Bits/tree/1.12) · [Upstream project](https://github.com/ChiselsAndBits/Chisels-and-Bits)

## Install

1. Create a Minecraft Java Edition 26.2 instance with [Fabric](https://fabricmc.net/use/installer/) or [NeoForge](https://docs.neoforged.net/user/docs/client/). Use Java 25 to launch it.
2. Open the [latest release](https://github.com/westernbear/ChiselsAndBits/releases/latest) and download the `.jar` for your loader, either `chiselsandbits-fabric-…` or `chiselsandbits-neoforge-…`.
3. Put that jar and the required loader dependencies in the instance's `mods` folder (Fabric: Fabric API, Architectury API, Fzzy Config, Fabric Language Kotlin; NeoForge: Architectury API, Fzzy Config, Kotlin for Forge — see the [matching dependency jars](docs/GETTING_STARTED.md#install) for tested versions and Modrinth links), then launch the loader profile.

## Start chiseling

![Chiseled Smooth Stone block with a recessed Block of Emerald inlay beside an uncarved Smooth Stone block in Minecraft 26.2, held with a Diamond Chisel](docs/images/emerald-inlay.png)

Start in Creative mode with a Diamond Chisel from the **Chisels and bits** tab and a block of Smooth Stone. Chisels start in **Single Bit** mode (left-click to carve a bit; right-click with a **Chiseled Bit** to place one). Hold **Shift + Mouse Wheel** while holding a chisel or bit to cycle modes, or bind **Radial Menu** in **Options → Controls → Key Binds → Chisels & Bits** to open the classic 1.12.2 mode wheel. Follow the [first build walkthrough](docs/GETTING_STARTED.md#your-first-inlay) to carve an 8×8 recess and place an emerald inlay.

## Build and test

Use JDK 25. The build writes loader jars to `fabric/build/libs/` and `neoforge/build/libs/`.

```bash
./gradlew build
./gradlew check
./gradlew :fabric:runClient
./gradlew :neoforge:runClient
```

See the [multiloader guide](docs/MULTILOADER.md) for loader-specific game tests and the [API migration guide](docs/API_MIGRATION.md) for add-on integrations.

## Performance

"Before" is the face-region mesher inherited from the original Chisels & Bits, as this port shipped it before the
rendering rewrite; "After" is the current one. Both run on the same decoded shapes of a 1.12 survival world with
**522,404 chiseled blocks** (50,666 distinct shapes), single-threaded on an Intel N100:

```bash
./gradlew :common:meshBenchmark -PbenchWorld=/path/to/world [-PbenchRadius=8]
```

**Heaviest view**: the 17×17-chunk window (render distance 8) holding the most geometry, with 82,872 chiseled
blocks and 7,394 distinct shapes. Times are the median of three runs.

| | Before | After | |
|---|---:|---:|---|
| Quads to draw | 19.3 M | 10.0 M | 48% fewer |
| Quads per chiseled block | 232.6 | 120.9 | |
| Meshing to load the area | 859 ms (11,193 builds) | 258 ms (7,394 builds) | 3.3× faster |

**Whole world**

| | Before | After | |
|---|---:|---:|---|
| Face extraction + merge, per shape | 73–89 µs | 31–34 µs | 2.2–2.8× faster |
| Quads per chiseled block | 178.6 | 90.9 | 49% fewer |
| Quads in total | 93.3 M | 47.5 M | 49% fewer |
| Meshes built loading the world once | 81,705 | 50,666 | one per distinct shape |

**This port's earlier NeoForge build** (not the original mod) redrew every chiseled block each frame through a block
entity renderer and the 1,000-entry FIFO model cache. Replaying that path in the benchmark over the heaviest view
rebuilds 11,122 models, about 844 ms of meshing, per frame. This is a simulation, not an in-game measurement. Both
loaders now bake chiseled blocks into the chunk mesh, which is rebuilt only when a chunk changes, so this cost is gone.

The "Before" column replays one render type per block, so it is a lower bound: the original meshed each render type a
block used. Times vary about ±10% between runs. In-game FPS depends on the GPU and render distance and is not part of
this benchmark.

What changed:

- Binary greedy meshing over 16-bit occupancy rows per palette state, instead of face-region lists merged pairwise.
- Faces between opaque bits inside a block, and block edges covered by an opaque neighbouring chiseled block, are not
  emitted.
- One mesh per distinct shape, kept on the shared shape instance (no size-bounded cache to thrash) and baked into the
  chunk mesh on both Fabric and NeoForge.

## Support and contributions

Use [GitHub Issues](https://github.com/westernbear/ChiselsAndBits/issues) for support and bug reports. See [contributing](CONTRIBUTING.md) for submitting a change and the [security policy](SECURITY.md) for private vulnerability reports.

Chisels and Bits is licensed under the [GNU Lesser General Public License v3.0](LICENSE.md).
