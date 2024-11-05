Page Updated 5/11/24

### Introduction

This sketch which is available from the OpenLCB_Single_Thread library manager. This library has a number of examples, however I am just working with the AVR2ServoNIO Sketch.

- One word of caution the version here has been edited to work with my setup.
- An updated version will be made available when David is happy with it.

----

### Arduino Nano Datasheet

This is the link to the [datasheet](https://docs.arduino.cc/resources/datasheets/A000005-datasheet.pdf)

----

### Hardware wiring

This diagram shows the current pins and the wire colours suggestion only.

![Screenshot 2024-10-19 153206](https://github.com/user-attachments/assets/057ddcf5-01f5-4f49-b207-33cceb1d0016)

----

### Outputs

The Arduino Nano is capable of suppling a very small amount of current drain from its pins so care must be taken by the user not to go over its limits. Read the datasheet to avoid damaging your Arduino.

----

### Inputs

The Nano inputs also have very limited voltage and current tolerances so care must be taken when working with them. Read the datasheet to avoid damaging your Arduino.

#### LEDs (light Emitting Diodes)

Depending on the type of diodes you use it is important to ensure the current draw is kept below 20 milliamps, this is done with a current limiting resistor of the correct value.

----

#### Servos

I use the SG90 servos from AliExpress, these so far have proven ok for me, however there are different types that are available. Just ensure you supply the Arduino shield through the 2.1 power jack. other wise you may see the Arduino Nano resetting it self due to voltage drops from the USB connector.

![Screenshot 2024-11-05 143310](https://github.com/user-attachments/assets/b9fe23b6-38d9-4bca-b0c3-2dffc8756b74)

----

#### Relays

If you want to use a relay it will need to a suitable relay module which is capable of being driven by 5 volt logic, with opto-isolation

![Screenshot 2024-10-19 153840](https://github.com/user-attachments/assets/d391400a-a950-4f82-8fb5-452bc93afc26)

----

### Inputs

The Arduino pins can only sink a limited amount of current so ensure you understand these limits before doing so.

-----

#### Switch / Push buttons

You have the option to use the Arduino weak pull up resistors to hole the output pin at approximately 5 volts, and when you ground out the input pin this will cause the module to send out an event. You can use toggle switches or momentary push buttons, depending on what you are trying to control.

----

#### Infrared Senor

I often use these modules for spot detection on my layout already. 

![Screenshot 2024-10-19 202100](https://github.com/user-attachments/assets/8b86e15c-88a4-443e-8b27-dc2175d10a4f)

----

#### Current detectors

I use the MERG DTC2 kits for block detection on my layout these will work well with this module.

![Screenshot 2024-10-19 202403](https://github.com/user-attachments/assets/b230fa1a-073a-4045-a3ef-a3f01ac7e6a4)

----

#### Diode Drop Detection

I have also been testing this kit from MERG for block detection.

![Screenshot 2024-10-19 202640](https://github.com/user-attachments/assets/d056eecb-2302-4802-965b-71611749ec47)
