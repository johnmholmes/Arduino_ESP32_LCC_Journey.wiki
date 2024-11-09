## Page Updated 8/11/24

----

## Important update

- Since starting this the main library has had a change which fixed the interrupt pin to Pin 2  from Pin 3.
- The Final version 0.1.4 offers you the ability to change this within the sketch as well as the Can crystal frequency and the SPI Pin used.

![Screenshot 2024-11-09 120722](https://github.com/user-attachments/assets/3a2b7939-4491-4470-8512-c7a1c3caa2a0)


### Introduction

While David's library offers lots of alternatives for hardware as in MCU choices and Can module choices. To help beginners I feel it is best to start of with a known platform to build up your experience with a new system. With David's help I choose the Arduino Nano and the MCP2515 to explore and document the journey.

### Hardware suggested By me

These items are readily available from various sources on the internet. I personally buy from Ali Express direct form China. The cost when I last purchased the equipment worked out about £6 for the MCU, shield, Can module, less the extra peripherals.

- Arduino Nano clone ATmega328 the [datasheet](https://docs.arduino.cc/resources/datasheets/A000005-datasheet.pdf)
- Arduino Nano sensor shield.
- MCP2515 Can module.
- 2 SG90 servos.
- Various LEDs.
- 330 ohm resistors.
- Various button, or toggle switches.
- Dupont connectors.
- [MERG](https://merg.org.uk/resources/cbus) CANUSB4 £12 less P+P at the time of writing this.

### Connecting Arduino & Can module

The MCP2515 module use [SPI](https://docs.arduino.cc/learn/communication/spi/) to communicate with the Arduino Nano.

MCP2515 Microchip [Datasheet](https://grobotronics.com/images/companies/1/MCP2515.pdf?1574684123509)

TJA1050 [Datasheet](https://grobotronics.com/images/companies/1/TJA1050.pdf?1574684188594)

The following are  pins used on the Arduino Nano.

- Pin 2 interrupts
- Pin 10 CS SS (Slave Select) (used to select the slave device, also known as CS or Chip Select)
- Pin 11 SI MOSI (Master Out Slave In)
- Pin 12 SO MISO (Master In Slave Out)
- Pin 13 SCK SCK (Serial Clock)
- It will require a 5v pin
- it will require a ground pin
- Pins 4,5,6,7,A0,A1,A2,A3 are used for input & outputs
- Pins A4, & A5 are used for servos
- Pins 0,1,2,A6, & A7 are not used in this series.


![mcp2515](https://github.com/user-attachments/assets/ab8688b0-e6f4-4332-b23f-a52b0dbe9827)

![mcp2515](https://github.com/user-attachments/assets/738f009c-dca1-49b4-85f1-fc7d685bde4b)

![canusb4_john](https://github.com/user-attachments/assets/8965b086-1c84-4e05-8b5a-6a34f8e0d89f)




