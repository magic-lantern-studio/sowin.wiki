This page describes how to build version 1.6.2 the SoWin GUI for Coin 3D. These instructions use the new CMake build environment (autoconf method has been deprecated). Original instructions may be found on the [BuildWithCMake](https://github.com/coin3d/coin/wiki/BuildWithCMake) wiki page in the coin project.

## Table of Contents
* [Dependencies](#dependencies)
* [Download the Source](#download-the-source)
* [SoWin Build Instructions](#sowin-build-instructions)
  * [Run CMake](#run-cmake)
  * [Build SoWin](#build-sowin)
  * [Install SoWin](#install-sowin)
* [Build CMake Package](#build-cmake-package)

# Dependencies

SoWin has the following dependencies:

* Git
* Microsoft Visual Studio 2022
* CMake v3.29.9
* Boost Libraries v1.66.0
* Doxygen v1.14.0
* Coin v4.0.0

See [Coin 4.0.0 Build Instructions for Windows](https://github.com/magic-lantern-studio/coin/wiki/Coin-4.0.0-Build-Instructions-for-Windows) for information on installing these dependencies.

# Download the Source

The Coin 3D SoWin source code resides on Github (https://github.com/magic-lantern-studio/sowin). It is in a Git repository and the following command can be used to retrieve the source:

````
git clone --recurse-submodules --branch magiclantern git@github.com:magic-lantern-studio/sowin sowin
````

This will create the _sowin_ directory. There are no sogui modifications made for the Magic Lantern project.

Note that the master branch contains the source from the original Coin3D Sowin v1.6.1 repository on Github. The master branch will not be modified unless it is necessary to be maintained (i.e. bug fixes) outside the scope of Magic Lantern.

# SoWin Build Instructions

These instructions focus on building the SoWin GUI library using CMake. The instructions are geared towards a Windows 10/11 host development platform.

## Run CMake

Use _cmake_ to generate a build environment with Visual Studio solutions and projects.

````
cmake -Hsowin -Bsowin_build -G "Visual Studio 17 2022" -A x64 -DCMAKE_INSTALL_PREFIX=C:\Coin3D -DCMAKE_PREFIX_PATH="C:\Coin3D" -DBOOST_ROOT=C:\local\boost_1_66_0 -DSOWIN_BUILD_DOCUMENTATION=OFF
````

This will create a **sowin_build** directory containing the build Visual Studio hierarchy. A Visual Studio Solution, SoWin.sln, will be created as well as the .vxproj project files.

## Build SoWin

Build the SoWin library, **SoWin1.dll**. In the Microsoft **cmd.exe** terminal, run:

````
cmake --build sowin_build --target ALL_BUILD --config Release -- /nologo /verbosity:minimal /maxcpucount
````

The **SoWin1.dll** artifact will be in _sowin_build/bin_ and the accompanying library definition, **SoWin1.lib**, will be in _sowin_build/lib_.

>[!Note]
> Use "_--config Debug_" to build the debug version of the library.

## Install SoWin

To install the library, header files and documentation, do the following:

````
cmake --build sowin_build --target INSTALL --config Release -- /nologo /verbosity:minimal /maxcpucount
````

>[!Note]
> Use "_--config Debug_" to install the debug version of the library.

The library will be installed in _C:\Coin3D\lib\SoWin1.dll_. The header files will be installed in the _C:\Coin3D\include_ directory. HTML pages are populated in the _C:\Coin3D\share\doc\SoWin\html_ directory.

# Build CMake Package

CPack is a tool within CMake that generates installers and packages for software projects.

cpack.d is not created by default. To create a build environment with cpack.d, add **-DCOIN_USE_CPACK=ON** to the CMake generation command above. For example:

````
cmake -Hsowin -Bsowin_build -G "Visual Studio 17 2022" -A x64 -DCMAKE_INSTALL_PREFIX=C:\Coin3D -DCMAKE_PREFIX_PATH="C:\Coin3D" -DBOOST_ROOT=C:\local\boost_1_66_0 -DSOWIN_BUILD_DOCUMENTATION=OFF -DCOIN_USE_CPACK=ON
````

## Install NSIS

If you intend to generate an installation package of the Coin library on Windows, [NSIS](https://nsis.sourceforge.io/Download) is required.

## Create Package

To create a package description for CMake, do the following:

~~~~~
cd sowin_build/cpack.d
cpack --config windows.cmake
~~~~~