# Getting started with Chisels and Bits

This guide covers Chisels and Bits v1.3.17, a port that preserves the classic controls, UI, and stability of AlgorithmX2's Minecraft 1.12.2 mod on Minecraft Java Edition 26.2 while fixing bugs and usability issues encountered in newer versions.

AlgorithmX2 created the original Chisels & Bits mod. [Original 1.12.2 release on CurseForge](https://www.curseforge.com/minecraft/mc-mods/chisels-bits/files/2720655) · [Original 1.12 source branch](https://github.com/ChiselsAndBits/Chisels-and-Bits/tree/1.12) · [Upstream project](https://github.com/ChiselsAndBits/Chisels-and-Bits)

## Install

1. Use Java 25 and install the loader for your Minecraft 26.2 instance. Follow the [Fabric installer guide](https://docs.fabricmc.net/players/installing-fabric/) or the [NeoForge client guide](https://docs.neoforged.net/user/docs/client/).
2. Download the Chisels and Bits jar for your loader from [v1.3.17 on GitHub Releases](https://github.com/westernbear/ChiselsAndBits/releases/tag/v1.3.17). Use the dependency links in the same row as your loader.
3. Place the Chisels and Bits jar and the dependency jars in that instance's `mods` folder. Start Minecraft with the selected loader profile.

| Loader | Chisels and Bits jar | Dependencies for v1.3.17 |
| --- | --- | --- |
| Fabric Loader 0.19.3 | `chiselsandbits-fabric-1.3.17+26.2.jar` | [Fabric API 0.155.2+26.2](https://modrinth.com/version/lVXlbH4w), [Architectury API 21.0.7 for Fabric](https://modrinth.com/version/1yQC4VvP), [Fzzy Config 0.7.6+26.2 for Fabric](https://modrinth.com/version/EQSFgLYw), [Fabric Language Kotlin](https://modrinth.com/version/bdhiINYC) |
| NeoForge 26.2.0.93 | `chiselsandbits-neoforge-1.3.17+26.2.jar` | [Architectury API 21.0.7 for NeoForge](https://modrinth.com/version/9D1cNuR2), [Fzzy Config 0.7.6+26.2 for NeoForge](https://modrinth.com/version/lGlPvgBc), [Kotlin for Forge](https://modrinth.com/version/sGsRJU5e) |

## Your first inlay

![Chiseled Smooth Stone block with a recessed Block of Emerald inlay beside an uncarved Smooth Stone block in Minecraft 26.2, held with a Diamond Chisel](images/emerald-inlay.png)

1. Open a Creative world. Take a **Diamond Chisel** from the **Chisels and bits** Creative tab and place two **Smooth Stone** blocks side by side (one to carve and one to keep uncarved for scale).
2. Chisels start in **Single Bit** mode by default — left-click to remove one bit at a time. To switch modes just like 1.12.2, hold **Shift + Mouse Wheel** while holding a chisel or bit, or bind **Radial Menu** in **Options → Controls → Key Binds → Chisels & Bits** (for example, to `Left Alt`) and hold that key to open the mode wheel.
3. Switch to **Grid Snapped 1/4 Size Cube** and left-click the four center quadrants on the front face of one Smooth Stone block to carve an 8×8 recessed alcove.
4. Take **Chiseled Bit – Block of Emerald** from the **Block bits** Creative tab (or search `block of emerald` in the Creative inventory). Hold the bit, switch its mode to **Grid Snapped 1/8 Size Cube** (or **Single Bit**), and right-click the center of the recess to place a flush emerald inlay.

![Classic 1.12.2 Chisels & Bits radial mode wheel opened in Minecraft 26.2 while holding a Diamond Chisel](images/radial-menu.png)

Return to the [README](../README.md) for the project overview and developer guides. If you run into trouble, [open an issue](https://github.com/westernbear/ChiselsAndBits/issues/new/choose) with your loader version and `logs/latest.log`.
