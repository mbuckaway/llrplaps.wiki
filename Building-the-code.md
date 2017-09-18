# How to Build the Code

## Required Applications

Building the code requires the following software to be installed:
* CMake (http://cmake.org)
* QT library (http://www.qt.io) (open source edition)

For Mac OSX, the current version of Xcode must be installed. While the xcode editor/project manager can be used, on Mac (and Linux), CLion is a better option as it directly supports git from github. On Windows, Microsoft Visual Studio 2015 or 2017 can be used. 2017 has direct support for cmake; however, cmake can be setup to generate MSVS solution and project files.

On Mac OSX, CMake should be installed in /Applications/Cmake.app and the command line tools installed. On Windows, should be installed on C:\program files\cmake and the cmake.exe program be added to the path.

On Mac OSX, QT must be installed into /Applications/QT. On Windows, QT must be installed in C:\Program Files\Qt.

## Directory layout

The top level directory is where the main repo is checked out. Required libraries are added under the thirdparty directory:
* top
* top->src - main code code
* top->thirdparty - llrptoolkit, etc.

On Windows, additionally, the libXML and libXSD libraries are check out and built in the thirdparty directory
