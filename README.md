# JeremySeq's Damage Indicators for Horizon

Damage numbers, a hit marker, and an arrow that shows where the damage came from.

This is an unofficial port of the Fabric mod **[JeremySeq's Damage Indicators](https://github.com/JeremySeq/DamageIndicators)** by **JeremySeq** to [Horizon](https://playhorizon.dev), the Rust rewrite of Minecraft: Java Edition. The idea, the design and the original code are theirs. They don't make, endorse or support this port, so please report problems with it [here](https://github.com/ItsTheLemon/horizon-damage-indicators/issues) and not to them.

| The original mod | |
| --- | --- |
| Source code | <https://github.com/JeremySeq/DamageIndicators> |

![Damage numbers on three mobs](screenshots/hit.jpg)

> **Multiplayer:** It shows other creatures' damage and health, which some servers don't allow. Check the rules of a server before you use it there.

## What it does

- **Damage numbers** pop up on everything you hurt.
- **Directional arrow** around the crosshair, pointing to whatever hit you.
- **Hit marker** when your attack lands.
- **Health bars** over mobs and a **blood overlay** when you are hurt.

## How to use it

Switches for each part are in **Options > Mods**.

## Screenshots

All taken in game with this port.

| ![The arrow shows where the hit came from](screenshots/hurt.jpg) |
| --- |
| The arrow shows where the hit came from |
| ![After a harder hit](screenshots/blood.jpg) |
| After a harder hit |

## Install

You need **Horizon Nightly 2026-12-24 (`ee172b7`) for Minecraft 26.4.1**. The mod hooks into the game's own code, so each release works on the exact Horizon build it names.

1. Download `jeremyseqsdamageindicators-2.3.1.hmod` from the [latest release](https://github.com/ItsTheLemon/horizon-damage-indicators/releases/latest).
2. Put it in the `horizon-native-mods` folder of your instance and turn it on in the Horizon launcher.
3. Start the game. The launcher builds the mod and asks you to allow native code. Native mods run with your user rights, so only allow ones you trust. All the source is here to read.

To build it from this folder: `horizon-launcher native-build path/to/horizon-damage-indicators`

## Credits and licence

- **JeremySeq's Damage Indicators** by JeremySeq, MIT. 
- Horizon port by [ItsTheLemon](https://github.com/ItsTheLemon), written with the help of AI (Claude).

This port is released under **MIT**, the original's licence: [LICENSE](LICENSE). The icon is cut from a screenshot of this port and isn't the original's logo.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
