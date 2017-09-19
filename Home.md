# Introduction

The llrplaps project is one to replace the laps system in use at the Forest City Velodrome in London, ON. Based in  RFID chips and readers, riders affix a chip to their bike, and the system tracks the speed and number of laps their rider. Previously, the MyLaps system was in use, but it was prohibitively expensive to maintain and the chips ended up costing $200ea. The new system has chips that cost $5. While are thankful to the author of the current laps system for his effort; however, it has proven to be unreliable. This project aims to replace the system with a custom coded application that simulates the MyLaps interface, and extend it to our needs. First and foremost, it must be easy to use and it my be maintainable by novice users.

# Overview

The code is based on a cross platform design using the QT framework and is intended to be written in C++ using the newer C++11/14 standards. CMake is used for the build system.

On Mac OSX and Linux the recommended development environment is CLion by Jetbrains and on Windows, Visual Studio 2017 is recommended. Both has CMake support.

To interface to the Impinj RFID reader, a modified version of LLRP Toolkit is used. Initially, only Imjinj readers and any others supporting the LLRP protocol will be supported. Addition protocols will be added as required. The LLRP toolkit required the libXML and libXSD libraries. On Mac and Linux, the XML and XSD libraries used are the ones contained on the system. On Windows, they are compiled separately.

## About the Project

* [[Building the code]]
* [[Coding Standards]]
