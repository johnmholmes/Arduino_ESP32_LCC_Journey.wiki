## Page updated 23/March/2025

----

### Introduction

As I expand the LCC network on my layout, I need to focus on developing the main mimic panel. This will be a large control panel responsible for managing every section of the layout. It will use momentary push buttons to control various available routes. Due to the number of inputs required, I will be using the Arduino Mega 2560, which provides a significantly larger number of digital GPIO pins compared to smaller boards.

Pin Considerations:

- Analog-only pins (A6 to A15) will not be used.
- We need 7 connections for the MCP2515 Can module. 
- Pin 53 CS (chip select)
- Pin 52 SCK (clock)
- Pin 51 MOSI (master out slave in)
- Pin 50 MISO (Master in Slave out)
- Pin 2 Interrupt 
  - Pins 0 and 1 will not be used, as they are typically reserved for serial communication (RX/TX) when programming the Mega.

Even the Arduino Mega will will have limitations for my layout, while I could  add i2c expander modules which could add extra 16 channels per device. My initial thoughts are it would be better to use two LCC nodes one controlling the inputs, and the second controlling the LED outputs.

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

