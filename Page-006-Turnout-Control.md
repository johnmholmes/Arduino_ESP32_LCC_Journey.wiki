## Page updated 4/11/24

----

## Library Version 0.1.0

This will be done using version 0.1.0 of the library as downloaded from the Arduino Library manager. While the sketch will work with the next release 0.1.1 some minor bugs may be found which we are looking at.

### Can Version Sketch

To create a node that will be used on a CanBus system use the following sketch AVR2ServoNIO. You will need to ensure JMRI is setup using version 5.9.5 and configure the connection in the drop down list to MERG Canusb.

### Stand alone Node Sketch

To use the mode as a stand alone module you do not need any of the CanBus items, and just program using JMRI and a USB lead. Ensure you have the grid connect adaptor setup with JMRI preferences.

----

## Demonstration 

I will just show this with the CanBus version as the configuration will be the same for each sketch version.

- Sketch being used AVR2ServoNIO
- Single turnout with servo on pin A4
- Toggle switch on Pin 4
- Route LEDs on pins 5 & 6


