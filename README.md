# BedWars HUD

A client-side Minecraft HUD that keeps your BedWars resources visible while you play. Track iron ingots, gold ingots, diamonds, and emeralds directly from your inventory.

[Modrinth project](https://modrinth.com/mod/bedwarshud) · [Report an issue](https://github.com/ItzNotRealyMe67/BedWars-HUD/issues)

## Features

- Live resource counts with Minecraft item icons
- Four styles — Vanilla, Minimal, Modern, and BedWars Compact
- Horizontal and vertical layouts
- Adjustable position and scale
- Individual resource visibility and a HUD toggle
- OneConfig integration

## Compatibility

| Loader | Minecraft versions | Settings |
| --- | --- | --- |
| Forge | 1.8.9 | OneConfig |
| Fabric | 1.21.11, 26.1, 26.1.1, 26.1.2, 26.2, 26.3, 26.4, 26.4.1 | OneConfig |

Choose the build matching both your Minecraft version and loader. This mod runs on the client.

## Installation

1. Install the matching Fabric Loader or Forge version.
2. Download the matching BedWars HUD jar from [Modrinth](https://modrinth.com/mod/bedwarshud).
3. Install the dependencies listed for that build. Fabric builds use OneConfig and its required dependencies. Forge 1.8.9 uses the legacy Forge OneConfig release.
4. Place the jar in your profile's mods folder and launch Minecraft.

## Customization

Open OneConfig and use the HUD editor to position and scale the display.

## Source layout

Download and extract the [source archive](BedWarsHUD-source-Fabric-Forge-1.8.9.zip) to access the projects below.

- fabric/ — Fabric multi-version Gradle project
- forge/legacy-1.8.9/ — Forge 1.8.9 and OneConfig project

## Building

Use the included Gradle wrapper. Fabric 1.21.11 requires JDK 21. Fabric 26.x projects require JDK 25. Legacy Forge uses a Java 8 toolchain and a compatible Gradle runtime.

From fabric/ on Windows run ./gradlew.bat :26.4.1:build. For Forge 1.8.9, open its project directory and run ./gradlew.bat build.

## Feedback

Report bugs or suggest features in [GitHub Issues](https://github.com/ItzNotRealyMe67/BedWars-HUD/issues). Include your Minecraft version, loader, and a description of the issue.

## Credits

Thanks to [Polyfrost](https://polyfrost.org/) for OneConfig and its mod development tooling. Third-party libraries retain their respective licenses.

## Future updates

More features and customization options are being planned. Suggestions are welcome.

NOTE: THIS MOD IS UNDER REVEIW ON MODRINTH AND IS NOT PUBLISHED YET.
