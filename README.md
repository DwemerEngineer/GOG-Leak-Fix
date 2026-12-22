# GOG and 1.7 Memory Leak Fix

An SKSE plugin for Skyrim Special Edition. GOG 1.6.1179 and Steam 1.7.99 and 1.7.104 keep textures in memory after you travel away from them. This plugin replaces the game's texture unloading code with the code the other versions use.

Download: https://www.nexusmods.com/skyrimspecialedition/mods/169302

To use it you need [SKSE](https://skse.silverlock.org) and [Address Library](https://www.nexusmods.com/skyrimspecialedition/mods/32444).

### Requirements
* [XMake](https://xmake.io) [2.8.2+]
* C++23 Compiler (MSVC, Clang-CL)

## Getting Started
```bat
git clone --recurse-submodules https://github.com/DwemerEngineer/GOG-Leak-Fix
cd GOG-Leak-Fix
```

### Build
To build the project, run the following command:
```bat
xmake build
```

> ***Note:*** *This will generate a `build/windows/` directory in the **project's root directory** with the build output.*

### Build Output (Optional)
If you want to redirect the build output, set one of or both of the following environment variables:

- Path to a Skyrim install folder: `XSE_TES5_GAME_PATH`

- Path to a Mod Manager mods folder: `XSE_TES5_MODS_PATH`

### Project Generation (Optional)
If you want to generate a Visual Studio project, run the following command:
```bat
xmake project -k vsxmake
```

> ***Note:*** *This will generate a `vsxmakeXXXX/` directory in the **project's root directory** using the latest version of Visual Studio installed on the system.*

### Upgrading Packages (Optional)
If you want to upgrade the project's dependencies, run the following commands:
```bat
xmake repo --update
xmake require --upgrade
```
