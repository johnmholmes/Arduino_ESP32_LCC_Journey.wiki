## Page Updated 28th March 2026

- The Arduino Nano examples have now be archived as I will not be taking them any further, I will leave this page here as it was part of the original journey.

----

### Archived examples

- The Nano R3 examples have been amended to use a config.h tab in the Arduino IDE. This allows for the two or three lines of code the end user will need to change from the examples provided.

![config h](https://github.com/user-attachments/assets/ea3351b4-a54e-4a57-b01c-f2f100381e29)

- There has been a name change from NoCan to Standalone. Also some example have been dropped as they had very little use.

----

### Introduction

While David's library offers lots of alternatives for hardware as in MCU choices and Can module choices. To help beginners I feel it is best to start of with a known platform to build up your experience with a new system. With David's help I choose the Arduino Nano R3 and the MCP2515 to explore and document the journey. This is not a good choice for people looking at building a large layout with more than 20 or 25 nodes. Due to the limited buffer size of the MCP2515. It maybe worth investigating the MCP2517 or 2518fd modules.

### Why Arduino Nano

While the Arduino Nano R3 has been around nearly a decade and recently had a new chip which will keep these in production for a long time. There is also a new model now available called the Arduino Nano R4. I am currently working with one of these which is still only available from the Arduino foundation. Hopefully soon the clones will become available at very reasonable cost savings. This will also allow for the same sensor shields to be used.

These Nano R3 unit are being pushed to their limits, while I thought they could used for single teaching of events. In January of 2025 David sent me another sketch which showed that we could use an Arduino Nano as a 13 output Node with the option for the 13 output to be taught a lot more depending on the end users requirement. We allowed for 40 Actions in total. This has now been added to the repository and is undergoing extensive testing now in April 2025. They will be seen to be powerful when used along side JMRI on my layout.

- Arduino Nano clone ATmega328p the [datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf)
- Arduino Nano sensor shield.
- MCP2515 Can module.
- SG90 servos.
- Various LEDs.
- 330 ohm resistors.
- Various button, or toggle switches.
- Dupont connectors.
- [MERG](https://merg.org.uk/resources/cbus) CANUSB4 £12 plus P+P at the time of writing this.

### Connecting Arduino & Can module

The MCP2515 module use [SPI](https://docs.arduino.cc/learn/communication/spi/) to communicate with the Arduino Nano.

MCP2515 Microchip [Datasheet](https://grobotronics.com/images/companies/1/MCP2515.pdf?1574684123509)

TJA1050 [Datasheet](https://grobotronics.com/images/companies/1/TJA1050.pdf?1574684188594)

The following are  pins used on the Arduino Nano R3 in the 2 Servo 11 input / output sketch.

- Pin 2 interrupts
- Pin 10 CS SS (Slave Select) (used to select the slave device, also known as CS or Chip Select)
- Pin 11 SI MOSI (Master Out Slave In)
- Pin 12 SO MISO (Master In Slave Out)
- Pin 13 SCK SCK (Serial Clock)
- It will require a 5v pin
- it will require a ground pin
- Pins 3,4,5,6,7,8,9,A0,A1,A2,A3 are used for input & outputs
- Pins A4, & A5 are used for servos
- Pins 0,1,2,A6, & A7 are not used in this series.


![mcp2515](https://github.com/user-attachments/assets/ab8688b0-e6f4-4332-b23f-a52b0dbe9827)

![Screenshot 2024-11-09 120722](https://github.com/user-attachments/assets/3a2b7939-4491-4470-8512-c7a1c3caa2a0)

### CANUSB4 Connection

While the CANUSB4 can be supplied with 12 volts and ground via the connector. I use the USB to supply 5 volts from the PC and ground the unit to the PC as well. We then must set the jump correctly to do this. It is also very important to connect up the Can H & L correctly between units as well as connecting the unit to a ground pin on the Arduino or ESP 32!

![canusb4_john](https://github.com/user-attachments/assets/8965b086-1c84-4e05-8b5a-6a34f8e0d89f)

### Nano Limitations!

In my opinion The Nano is suitable for medium size layout which I class my home loft layout to be, at 24 foot x 23 foot with a 8 foot x 4 foot island section. As most of the heavy lifting will be done by a windows based PC running JMRI to control automation.

### Time to Change Direction

This may be the last time I update the Nano R3 examples.




