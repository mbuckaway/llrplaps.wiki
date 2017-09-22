# How to Build the Code

## Required Applications

Operating systems supported:
* Windows 10
* Mac OSX 10.11 or better
* Any recent Linux (Ubuntu preferred)

Please note the main target platform for the project is Windows, so all development work must work and run on Windows.

Building the code requires the following software to be installed:
* CMake (http://cmake.org)
* QT library (http://www.qt.io) (open source edition)

For Mac OSX, the current version of Xcode must be installed. While the xcode editor/project manager can be used, on Mac (and Linux), CLion is a better option as it directly supports git from github and cmake as a project builder. On Windows, Microsoft Visual Studio 2015 or 2017 can be used. MSVS 2017 has direct support for cmake; however, cmake can be setup to generate MSVS solution and project files. A recent version of the Windows script host is required to build the libXSLT and libXML libraries on Windows.

On Mac OSX, CMake should be installed in /Applications/Cmake.app and the command line tools installed (Run the CMAke.app, and find the Install Command Line Tools menu option). On Windows, should be installed on C:\program files\cmake and the cmake.exe program be added to the path.

On Mac OSX, QT must be installed into /Applications/Qt. On Windows, QT must be installed in C:\Program Files\Qt. The CMake files assume these locations.

## Directory layout

The top level directory is where the main repo is checked out. Required libraries are added under the thirdparty directory:
* top
* top->src - main code code
* top->thirdparty - llrptoolkit, etc.

The thirdparty directory is added by the build script (see below)

## Getting the code

Setup a spot for development and use your favour git tool to clone the llrplaps repo:

*  mkdir src
*  cd src
*  git clone http://github.com/mbuckaway/llrplaps

## Build Thirdparty

Two scripts are provided to deal with building the LLRPToolKit and it's dependancies (if any).

* On Mac/Linux, run "bash build3rdparty.sh
* On Windows, run "build3rdparty.cmd"

These script will clone the required repos under the thirdparty directory and build each dependancy. These scripts do not do any error checking, so any failures in building the libXSLT or libXLM libraries must be resolved before the LLRPToolkit will build.

## Building the code

From the top level llrplaps directory, run the following commands:
* mkdir build
* cd build
* cmake ..
* make

On Windows, an additional option is required to build from the command line:
* mkdir build
* cd build
* cmake -G "NMake Makefiles" ..
* nmake

Optionally, on Mac/Linux, point CLion to git clone directory, and CLion will run cmake. You can then build the code from CLion.

To build the code for Visual Studio, run the following:
* MSVS 2015: cmake -G "Visual Studio 14 2015" 
* MSVS 2017: cmake -G "Visual Studio 14 2017"

Open the llrplaps.sln solution with Visual Studio, and compile. 32bit mode is not supported. 
 
