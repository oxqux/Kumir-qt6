Kumir 2.x programming system
============================

***NOTE*** Maintainers from AltLinux please read this: [MAINTAINERS_ru.md](MAINTAINERS_ru.md) (in Russian).

Branches and tags
-----------------

Branch `master` contains Russian Algorithmic language implementation and all 
system modules, even not included in release.

Branch `python` contains Python-3 language implementation.

Releases are maked by tags and lists of excluded modules.
Run `remove-unstable-modules-v.X.X.X.sh` before bundling source package.

Build requirements (Linux)
--------------------------

1. CMake version at least 3.10
2. Python interpreter version at least 3.6
3. Qt 6 SDK with the Core, Gui, Widgets, Network, PrintSupport, Svg, Xml,
   DBus, Concurrent and Core5Compat modules
4. KDE Frameworks 6 development files: KTextEditor, KSyntaxHighlighting,
   KF6 CoreAddons and KF6 XmlGui
5. ZLib development files
6. Boost 1.54.0 development files. Required Boost files are bundled into
this repository, but you can use your distribution provided package by 
deleting `src/3rdparty/boost-1.54.0`
7. LLVM development files version at least 3.4 are optional to build native code
generation feauture
8. Python development files at least 3.2 in case of building branch `python`

Qt 6 is the default and supported configuration. Qt 5 support is kept in the
build scripts but is not tested.

The KTextEditor-based editor needs KDE Frameworks 6 and is enabled by default
on Linux. Elsewhere it is off by default; pass `-DKUMIR2_WITH_KTEXTEDITOR=ON`
to build it, or `-DKUMIR2_WITH_KTEXTEDITOR=OFF` to use the legacy editor only.

Build requirements (Windows)
----------------------------

1. CMake version at least 3.10
2. Python interpreter version at least 3.6
3. Visual Studio 2022 with the MSVC v143 toolchain
4. Qt 6 SDK for MSVC 2022, for example `C:/Qt/6.8.3/msvc2022_64`, with the
   Core, Gui, Widgets, Network, PrintSupport, Svg, Xml, Concurrent and
   Core5Compat modules
5. ZLib development files; Boost is bundled in this repository

KTextEditor needs KDE Frameworks 6 and is not supported on Windows. The
legacy editor is used there, so configure with
`-DKUMIR2_WITH_KTEXTEDITOR=OFF`.

Build and source-install instructions (Linux)
---------------------------------------------

Meet all requirements (see above).

Configure and build out of tree with Ninja:
```
cmake -S . -B build -G Ninja \
    -DUSE_QT=6 \
    -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)
```

The IDE binary is `build/bin/kumir2-ide`.

To install into `/usr/local` run:
```
cmake --install build
```

Pass `-DCMAKE_INSTALL_PREFIX=` to cmake for a custom prefix.

The default editor uses KTextEditor. The legacy editor backend can be
selected in the settings; the `Application/UseNewEditor` key in the
`CoreGUI.conf` settings file switches between them.

AppImage (Linux)
----------------

A portable AppImage can be built after a release build with:
```
APPIMAGE_EXTRACT_AND_RUN=1 scripts/appimage/build-appimage.sh
```

See `packaging/appimage/README.md` for tool requirements and details.

Build instructions (Windows)
----------------------------

Open the "x64 Native Tools Command Prompt for VS 2022" and configure an
out-of-tree build with Ninja:
```
cmake -S . -B build -G Ninja ^
    -DUSE_QT=6 ^
    -DCMAKE_BUILD_TYPE=Release ^
    -DCMAKE_PREFIX_PATH=C:/Qt/6.8.3/msvc2022_64 ^
    -DKUMIR2_WITH_KTEXTEDITOR=OFF
cmake --build build -j 4
```

The IDE binary is `build/bin/kumir2-ide.exe`. If Ninja keeps re-running
CMake in a loop, delete `build` and add `-DCMAKE_SUPPRESS_REGENERATION=ON`
to the configure command.

Deployment 3-rd party libraries (Windows)
-----------------------------------------

Copy the Qt runtime next to the IDE binary with `windeployqt`:
```
C:/Qt/6.8.3/msvc2022_64/bin/windeployqt.exe --release ^
    --compiler-runtime build/bin/kumir2-ide.exe
```
