## Page updated 28th March 2026

- The Arduino Mega examples have now be archived as I will not be taking them any further, I will leave this page here as it was part of the original journey.

----

### Archived examples

----

### Introduction

As I expand the LCC network on my layout, I need to focus on developing the main mimic panel. This will be a large control panel responsible for managing every section of the layout. It will use momentary push buttons to control various available routes. Due to the number of inputs required, I will be using the Arduino Mega 2560, which provides 63 digital GPIO pins a significantly larger number compared to smaller boards.

Pin Considerations:

<img width="707" height="512" alt="Screenshot 2025-10-23 193833" src="https://github.com/user-attachments/assets/1b7bf8af-5543-4864-bff6-008c271dd3f8" />

- We need 7 connections for the MCP2515 Can module. 
- Pin 53 CS (chip select)
- Pin 52 SCK (clock)
- Pin 51 MOSI (master out slave in)
- Pin 50 MISO (Master in Slave out)
- 5 volt
- GND
- Pin 2 Interrupt 
  - Pins 0 and 1 will not be used, as they are typically reserved for serial communication (RX/TX) when programming the Mega.
  - Pins 3 - 49 make up the array for inputs or outputs 47 in total.  However careful consideration needs to taken not to expose the GPIO to over current draw or supply.
  - Pins A0 to A15 would bring the pin count up to 63 channels

Input consideration:

- Route selection
   - This could end up with a large number of push buttons being required.
- Individual Turnout control
   - This would be around 30 or more servos to control.
- Layout lighting
   - This would be handy.


Output consideration:

- Block detection
  - There will be about 30 or 40 blocks to represent.
- Turnout Position indication
  - Each turnout would require 2 LEDs to show its current position.
- Route indication
  - This would require the same number of LEDs as the block detection.

----

### Pinout

![mega pinout](https://github.com/user-attachments/assets/0778f2d9-f4b7-4fa3-8e38-4063e8aa8063)

### PWM Pins

- We have 16 PWM pins 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 44, 45, 46
- Pin 2 we use for the SPI interrupt so that means we only have 15 available for our sketches.
- For the fire effect current sketch uses two Pins. In the future sketch I will look at dropping this to one pin instead. and add a separate segment in the CDI.


### Sketch Examples

- 48 I/O example
- 63 output example
- 63 input example

- 24 input and 24 output is currently being tested and can be seen in the latest YouTube video.

Each of these examples offer me a wide range of user cases. At this stage I am testing them with a USB lead using Grid Connect Adapter. I can make the MCP2515 example available now. However I am looking at using the MCP2518FD module to improve buffering.






