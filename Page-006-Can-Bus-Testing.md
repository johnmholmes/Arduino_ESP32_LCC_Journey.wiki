## Page updated 26/March/2015

----

### Introduction

LCC is really when used on a two wire Can Bus network. It does not rely on a PC to be involved other than for configuration of the nodes. Which is done by using a suitable PC to Can Bus interface. There are a number of commercial available options, or a do it yourself build kit from MERG(Model electronic railway group) [Link](https://merg.org.uk). This is my preferred solution as I am comfortable soldering kits.

### CANUSB4 Connection

While the CANUSB4 can be supplied with 12 volts and ground via the connector. I use the USB to supply 5 volts from the PC and ground the unit to the PC as well. We then must set the jump correctly to do this. It is also very important to connect up the Can H & L correctly between units as well as connecting the unit to a ground pin on the Arduino or ESP32!

![canusb4_john](https://github.com/user-attachments/assets/8965b086-1c84-4e05-8b5a-6a34f8e0d89f)

### Termination resistors

Please ensure you follow the recommendations and have two 120 ohm termination resistors at each end of the bus.