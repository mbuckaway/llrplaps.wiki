# Introduction

The llrplaps project is one to replace the laps system in use at the Forest City Velodrome in London, ON. Based in  RFID chips and readers, riders affix a chip to their bike, and the system tracks the speed and number of laps their rider. Previously, the MyLaps system was in use, but it was prohibitively expensive to maintain and the chips ended up costing $200ea. The new system has chips that cost $5. While are thankful to the author of the current laps system for his effort; however, it has proven to be unreliable. This project aims to replace the system with a custom coded application that simulates the MyLaps interface, and extend it to our needs. First and foremost, it must be easy to use and it my be maintainable by novice users.

# Overview

The code is based on a cross platform design using the QT framework and is intended to be written in C++ using the newer C++11/14 standards. CMake is used for the build system.

On Mac OSX and Linux the recommended development environment is CLion by Jetbrains and on Windows, Visual Studio 2017 is recommended. Both has CMake support.

To interface to the Impinj RFID reader, a modified version of LLRP Toolkit is used. Initially, only Imjinj readers and any others supporting the LLRP protocol will be supported. Addition protocols will be added as required. The LLRP toolkit required the libXML and libXSD libraries. On Mac and Linux, the XML and XSD libraries used are the ones contained on the system. On Windows, they are compiled separately.

## Project Feature Set

Some of the features of the application will be:
* a monithical GUI application that a normal user can start and stop the application without special privileges * * connect to a local or remote MYSQL database and optionally support SQLite in the future.
* be able to manage a database of users including contact information, RFID chips, emergency contact information
* have the ability to "burn" a RFID chip from the application using a separate reader
* connect to a multi-port Impinj reader to read laps (ports on the reader to be selectable)
* be able to hold session time information with the ability to assign multiple sessions per day and support for recurring sessions
* be able to hold historical data for riders by session, by day, by month, and by year
* be able to email session stats to a user at the end of a session
* be able to upload a HTML page to a remote server with session stat information for all users in the session at the end of a session
* keep track of track records such as fastest lap, most laps, etc..
* be able to determine speed of the riders on the black and blue lines separately based in RFID reader antenna port and display it on a separate monitor or device (experimental - may not be possible)
* future support for iOS and Andriod apps for connecting to the database for stats.

## Menu

* [[Building the code]]
* [[Coding Standards]]
