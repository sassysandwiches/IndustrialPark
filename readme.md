# Industrial Park — Sassysandwiches Edition

[![Release](https://img.shields.io/github/v/release/sassysandwiches/IndustrialPark)](https://github.com/sassysandwiches/IndustrialPark/releases)
[![Latest release downloads](https://img.shields.io/github/downloads/sassysandwiches/IndustrialPark/latest/total)](https://github.com/sassysandwiches/IndustrialPark/releases)
[![Build](https://github.com/sassysandwiches/IndustrialPark/actions/workflows/build.yml/badge.svg)](https://github.com/sassysandwiches/IndustrialPark/actions/workflows/build.yml)
[![Discord](https://img.shields.io/discord/446321271635050506?logo=discord&logoColor=white)](https://discord.gg/9eAE6UB)

This unofficial fork of [Industrial Park](https://github.com/igorseabra4/IndustrialPark) is maintained by [sassysandwiches](https://github.com/sassysandwiches). The original editor was created by igorseabra4, Pepperpot, EnergyDrink, and contributors from the Heavy Iron Modding community.

## What's different in this edition?

- **BSP imports** now write vertex normals when **Normals** is checked and disable normal-based lighting when it is unchecked. This fixes a level-loading crash reproduced in *Scooby-Doo! Night of 100 Frights* on Dolphin. To repair an affected BSP, reimport the source model and save the archive.
- **Application updates** come from [this fork's releases](https://github.com/sassysandwiches/IndustrialPark/releases). Shared [editor resources](https://github.com/igorseabra4/IndustrialPark-EditorFiles) still come from the original project.

## Supported games

![Screenshots of the Industrial Park Editor](https://github.com/igorseabra4/IndustrialPark/assets/12785991/6c3e7981-b69b-4e56-b081-243d30a4cd54)

**Industrial Park** is an archive viewer and editor for the following games developed by Heavy Iron Studios:

* SpongeBob SquarePants: Battle For Bikini Bottom (2003)
* The SpongeBob SquarePants Movie (2004)
* Scooby-Doo: Night of 100 Frights (2002)
* The Incredibles (2004)
* The Incredibles: Rise of the Underminer (2005)
* Ratatouille (January 18th, 2006 Prototype)

for the following platforms:

* GameCube
* Xbox
* Playstation 2
* PC (Incredibles and ROTU only)

The tool (whose namesake is one of the levels in Battle For Bikini Bottom) can create, open, display, extract data from, edit and save the HIP/HOP archive files used in the games and contains multiple functions to aid on custom level creation. It was used by video game developer [Purple Lamp Studios](https://www.purplelamp.com/) during the development of [SpongeBob SquarePants: Battle for Bikini Bottom - Rehydrated](https://www.purplelamp.com/projects/spongebob-squarepants-rehydrated/) to aid on extracting data from the original game.

## Installation
> [!IMPORTANT]
> Industrial Park is compatible with **Windows** (Windows 10 Version 1607 or later), and requires [.NET Desktop Runtime 10.x](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) and Direct3D 11 support. It can be run on Linux using the Wine compatibility layer, [see here](https://www.heavyironmodding.org/wiki/Industrial_Park_(level_editor)#Instructions_for_Running_on_Linux_(Ubuntu)) for details, though not all features may work as expected.

1. Open [Sassysandwiches Edition releases](https://github.com/sassysandwiches/IndustrialPark/releases) and download the `IndustrialPark_vYYYY.MM.DD.zip` file under **Assets**. The **Source code** archives do not include the app.
2. Extract the entire ZIP into a new folder and run `IndustrialPark.exe`. Keep the bundled folders and `Updater.exe` alongside it.
3. Drag .HIP or .HOP files into the window to open them, or go to `Archive Editor > Open Level` to open a level.

This repository and the releases are provided as-is. No original game files are included, and you must provide your own copy of one of the games to use Industrial Park.

## Build from source

With Git and the .NET 10 SDK installed on Windows, clone the fork with its submodules and build the solution.

```powershell
git clone --recurse-submodules https://github.com/sassysandwiches/IndustrialPark.git
cd IndustrialPark
dotnet build IndustrialPark.sln -c Release -m:1
```

The editor is at `IndustrialPark\bin\Release\net10.0-windows\IndustrialPark.exe`. Keep RenderWareFile at the commit selected by this repository for compatibility. See [build and packaging instructions](build.md) for details.

## How to Use
Please see the project's [page on the Heavy Iron Modding wiki](https://heavyironmodding.org/wiki/Industrial_Park_(level_editor)) for additional information, including the links to the complete user guide/tutorials. It's highly recommended to read the [Essentials Series](https://heavyironmodding.org/wiki/Essentials_Series), which teaches the basics of how to create mods using Industrial Park.

If you're stuck, feel free to join the [Heavy Iron Modding Discord server](https://discord.gg/9eAE6UB) and ask in the #help channel.

## Disclaimer
This repository contains LLM-generated code, and allows pull requests containing LLM-generated code. As these tools are meant to assist and not replace the work of human developers, all existing code has been, and all future code must continue to be, read, reviewed, tested and validated by a human before being merged into the master branch or published in a release.
