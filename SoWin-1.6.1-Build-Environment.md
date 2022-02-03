This page describes how to build version 1.6.1 the SoWin GUI for Coin 3D. These instructions use the new CMake build environment (autoconf method has been deprecated). Original instructions may be found on the [BuildWithCMake](https://github.com/coin3d/coin/wiki/BuildWithCMake) wiki page in the coin project.

## Table of Contents
* [Dependencies](#dependencies)
* [Download the Source](#download-the-source)
* [Use the Magic Lantern Branch](#use-the-magic-lantern-branch)
* [SoWin Build Instructions](#sowin-build-instructions)
  * [Run CMake](#run-cmake)
  * [Build SoWin](#build-sowin)
  * [Install SoWin](#install-sowin)

# Dependencies

SoWin has the following dependencies:

* Git
* Microsoft Visual Studio 2017
* CMake
* Boost Libraries
* Doxygen

# Download the Source

The Coin 3D SoWin source code resides on Github (https://github.com/magic-lantern-studio/sowin). It is in a Git repository and the following command can be used to retrieve the source:

````
git clone --recurse-submodules --branch magiclantern https://github.com/magic-lantern-studio/sowin sowin
````

This will create the _sowin_ directory and set the branch to _magiclantern_, bringing in the sogui modifications made for the Magic Lantern project.

Note that the master branch contains the source from the original Coin3D Sowin v1.6.1 repository on Github. The master branch will not be modified unless it is necessary to be maintained (i.e. bug fixes) outside the scope of Magic Lantern

# SoWin Build Instructions

These instructions focus on building the SoWin GUI library using CMake. The instructions are geared towards a Windows 10 host development platform.

## Run CMake

Use _cmake_ to generate a build environment with Visual Studio solutions and projects.

````
cmake -Hsowin -Bsowin_build -G "Visual Studio 2015" -A x64 -DCMAKE_INSTALL_PREFIX=C:\Coin3D -DCMAKE_PREFIX_PATH="C:\Coin3D" -DBOOST_ROOT=C:\local\boost_1_66_0 -DSOQT_BUILD_DOCUMENTATION=OFF
````

This will create a **sowin_build** directory containing the build Makefile hierarchy.

## Build SoWin

Build the SoWin library, **SoWin.dll**:

````
cmake --build sowin_build --target ALL_BUILD --config Release -- /nologo /verbosity:minimal /maxcpucount
````

## Install SoWin

To install the library, header files and documentation, do the following:

````
cmake --build sowin_build --target INSTALL --config Release -- /nologo /verbosity:minimal /maxcpucount
````

The library will be installed in _C:\Coin3D/lib\SoWin.dll_. The header files will be installed in the _C:\Woin3D\include_ directory. HTML pages are populated in the _???_ directory. The manual pages are installed into _???_.