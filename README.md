# Serious Engine

[![Build status](https://ci.appveyor.com/api/projects/status/32r7s2skrgm9ubva?retina=true)](https://ci.appveyor.com/project/SeriousAlexej/Serious-Engine)

### Video Demonstration (YouTube, clickable)
[![Feature Showcase](https://img.youtube.com/vi/0rrdHwJSGF8/maxresdefault.jpg)](https://youtu.be/0rrdHwJSGF8)

Enhanced and somewhat fixed version of engine tools (Modeler, World Editor)
* Compatible with 1.07!
* Engine now supports **A LOT** more image formats for texture creation (such as PNG for example)
* Serious Modeler can now import skeletal animations! (baked into vertex frame animation during the import for compatibility)
* Added Property Tree for Serious Editor for more convenient workflow!
* Updated version of `assimp`, more import formats are available!
* Modeler upgrade to correctly read imported UV map without tears at seams (previously required creation of additional surfaces at seams to avoid that problem)
* Modeler has convenient UI for configuring model instead of manual script writing
* Replaced missing `exploration3D` library with `assimp` (for importing 3D models into Modeler / World Editor)
* Added ability to import UV maps (with up to 3 channels) when converting 3D model into brush (World Editor)
* World Editor bugfix to correctly display color selection window
* New advanced UV mapping tools for World Editor

<details>
  <summary>Skeletal animation demos</summary>
  
  <p align="center">
  Skeletal animation import support in Serious Modeler
  </p>
  <p align="center">
    <img src="https://raw.githubusercontent.com/SeriousAlexej/Serious-Engine/master/Help/run_flesh.gif">
  </p>
  <p align="center">
  Same model with automatically generated triangles per each bone
    <img src="https://raw.githubusercontent.com/SeriousAlexej/Serious-Engine/master/Help/run_bones.gif">
  </p>
</details>

<details>
  <summary>New Property Tree in Serious Editor</summary>

  <p align="center">
    <img src="https://raw.githubusercontent.com/SeriousAlexej/Serious-Engine/master/Help/editor_property_tree.gif">
  </p>
  <p align="center">
    <img src="https://raw.githubusercontent.com/SeriousAlexej/Serious-Engine/master/Help/editor_property_tree_2.gif">
  </p>
</details>

<details>
  <summary>New 3D formats importing demos</summary>
  
  <p align="center">
  Importing 3D meshes with multiple UV maps as brushes in World Editor
  </p>
  <p align="center">
    <img src="https://raw.githubusercontent.com/SeriousAlexej/Serious-Engine/master/Help/editor_model.gif">
  </p>
  
  <p align="center">
  List of new supported 3D file formats
  </p>
  <p align="center">
    <img src="https://raw.githubusercontent.com/SeriousAlexej/Serious-Engine/master/Help/modeler_formats.gif">
  </p>
  
  <p align="center">
  Modeler correctly imports UV map without distorsions by default
  </p>
  <p align="center">
    <img src="https://raw.githubusercontent.com/SeriousAlexej/Serious-Engine/master/Help/modeler.gif">
  </p>
</details>

<details>
  <summary>World Editor mapping demos</summary>
  
  <p align="center">
  3D Importing with UV maps - General demo:
  </p>
  <p align="center">
    <img src="https://raw.githubusercontent.com/SeriousAlexej/Serious-Engine/master/Help/Import3D_Demo.gif">
  </p>
  
  <p align="center">
  Advanced mapping - General demo:
  </p>
  <p align="center">
    <img src="https://raw.githubusercontent.com/SeriousAlexej/Serious-Engine/master/Help/AdvancedMapping_Demo.gif">
  </p>
  
  <p align="center">
  Advanced mapping - Rotation alignment:
  </p>
  <p align="center">
    <img src="https://raw.githubusercontent.com/SeriousAlexej/Serious-Engine/master/Help/AdvancedMapping_Rotate.gif">
  </p>
  
  <p align="center">
  Advanced mapping - Alignment by adjacent edge:
  </p>
  <p align="center">
    <img src="https://raw.githubusercontent.com/SeriousAlexej/Serious-Engine/master/Help/AdvancedMapping_Adjacent.gif">
  </p>
  
  <p align="center">
  Advanced mapping - Alignment by tangent edge:
  </p>
  <p align="center">
    <img src="https://raw.githubusercontent.com/SeriousAlexej/Serious-Engine/master/Help/AdvancedMapping_Tangent.gif">
  </p>
  
  <p align="center">
  Advanced mapping - Alignment by adjacent and tangent edges:
  </p>
  <p align="center">
    <img src="https://raw.githubusercontent.com/SeriousAlexej/Serious-Engine/master/Help/AdvancedMapping_Adjacent_Tangent.gif">
  </p>
</details>

### Building

To build Serious Editor EX and Serious Modeler EX, you'll need Visual Studio 2022 (Professional or Community edition), CMake on PATH, and all git submodules checked out (`git submodule update --init`).

Do not use spaces in the path to the sources.

Configure, build, and install with CMake:

```bash
cmake -S Sources -B ../Serious-Engine-build -G "Visual Studio 17 2022" -A Win32
cmake --build ../Serious-Engine-build --config Release
cmake --install ../Serious-Engine-build --prefix ../Serious-Engine-install
```

`cmake --install` assembles the runtime tree in the prefix you choose: the executables, `EngineEX.dll`, `SeriousEngineCAPI.dll`, `qtwinmigrate.dll`, the crash reporter, and the Qt runtime DLLs and plugins (Qt deployment runs at install time). Build the Release configuration: the bundled Qt6 submodule only ships release libraries, so Debug does not link.

You can point the install directory right at your game's 1.07 `Bin` (i.e. for steam edition it will be something like `D:\Steam\steamapps\common\Serious Sam Classic The Second Encounter\Bin`).

Do not forget to also copy the `SE1_10_AdditionalData.gro` to your game's root directory (the one which contains `Bin`).

### License

Serious Engine is licensed under the GNU GPL v2 (see LICENSE file). The original Serious Engine 1.10 sources this project derives from carry the same GNU GPL v2 license (see `Licenses/SeriousEngine_LICENSE`).

The tools bundle the following third-party libraries, each covered by its own license:

* Qt 6 (located in `Sources/Qt6`) by The Qt Company Ltd. (license text in `Licenses/Qt_LICENSE`)
* qtwinmigrate (located in `Sources/qtsolutions/qtwinmigrate`) by Digia Plc and the Qt Project — BSD license (Qt Solutions component, see `Licenses/qtwinmigrate_LICENSE`)
* assimp, the Open Asset Import Library (located in `Sources/assimp`) by the assimp team — BSD-style license (see `Licenses/assimp_LICENSE`)
* CrashRpt (located in `Sources/CrashRpt`) by The CrashRpt Project Authors — BSD-style license (see `Licenses/CrashRpt_LICENSE`); CrashSender statically links the third-party libraries bundled with it (`zlib`, `minizip`, `libjpeg`, `libpng`, `tinyxml`, `libogg`, `libtheora` — their license texts live under `Sources/CrashRpt/thirdparty/`)
* Tango Icon Library — released to the Public Domain (see `Licenses/TangoIconLibrary`)
