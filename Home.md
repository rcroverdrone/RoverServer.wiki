Welcome to the RoverServer wiki!

RoverServer is the code one the Raspberry Pi end of Project Rover.

Project Rover is a remotely controlled 6WD chassis for surveying the crossbase of houses for water damage.

RoverServer has been broken down into multiple parts:
* Web interface, most likely this will be the final product, control of the Rover from any device connected to the local network.

Discarded:
* Python Curses, Interface used during development for test driving, gives rudimentary control to test systems. Based off command line but has a bit of GUI involved.
* Driver Station, inspired by the Driver Station for FRC, this is a desktop application to interface with the Rover. However, due to JAVA speed limitations, this may not be very viable. The Web interface is still preferred.