## Page updated 5/December/24

----

## Library Version 0.1.5

With the release of 0.1.5 in November my examples work with the main library installed onto your PC with the Arduino IDE.

### Can Version Sketch

To create a node that will be used on a CanBus system use the following sketch AVR2Servo8IO. You will need to ensure JMRI is setup using version 5.9.6 and configure the connection in the drop down list to MERG Canusb.

### Stand alone Node Sketch

To use the mode as a stand alone module you do not need any of the Can Bus items, and just program using JMRI and a USB lead. Ensure you have the grid connect adaptor setup with JMRI preferences.

- This sketch could be used for single, crossover, or even 3 way turnout. each would require a different approach for the logic to give satisfactory results.
- The single turnout is by far simplest see below.
----

## Single Turnout Demonstration 

I will just show this with the NoCan version as the configuration will be the same for each sketch version.

- Sketch being used AVR2Servo8IONoCan
- Single turnout with servo on pin A4
- Momentary push button on Pin 4
- Route LEDs on pins 5 & 6


