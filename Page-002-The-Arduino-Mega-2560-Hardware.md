## Page updated 16th April 2025

----

### Introduction

As I expand the LCC network on my layout, I need to focus on developing the main mimic panel. This will be a large control panel responsible for managing every section of the layout. It will use momentary push buttons to control various available routes. Due to the number of inputs required, I will be using the Arduino Mega 2560, which provides 48 digital GPIO pins a significantly larger number compared to smaller boards.

Pin Considerations:

- Analog-only pins (A6 to A15) will not be used.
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
  - Pins A0 to A5 would bring the pin count up to 53 channels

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

----

### Mega Hardware

The Arduino Mega 2560 I was using was this one. Which comes with the various breakout pins included. This should help keep the cost to around £15 depending on postage and packing to your locations. This includes the cost of the MCP2515 module

![Screenshot 2025-03-27 114033](https://github.com/user-attachments/assets/94516da4-3ced-4fbf-b5ef-5d80993b5b8b)

- An issue has been found with this Mega during testing for using an IO i2c expander has shown we can not use the normal pins used for i2c which would be  pin 20 SDA and pin 21 SCL. This has been reported to the device manufactures for their feedback.
- We have found the issue to be pin 21 which is outputting 5 volts. This means I will work with a standard Arduino Mega instead with the standard sensor shield on top.

----

### Sketches:

47 I/O Version:

- I plan to test out various sketches, but the initial sketch will be a 47 channel I/O version which will allow for either input or outputs. Which will offer a wider user experience for others. This is just an expansion of the 13 I/O sketch. Its limitation is only being able to have one event being taught to a GPIO pin. However the way I plan to use this is not an issue.

Screen shot:-

![Screenshot 2025-03-23 063140](https://github.com/user-attachments/assets/0e13a31e-4f29-4b7f-8bb1-d5b401d413cb)

----

### MCP2515 Wiring

This picture shows the Dupont wire connections I use. These should be hot glued or super glued  between the 7 pins Dupont on the MCP, and the MEGA ends I ten to only glue the 6 less the interrupt. Only once the unit has been tested to ensure reliable connection over time.

![Screenshot 2025-03-27 120337](https://github.com/user-attachments/assets/d33c866a-1e0b-4572-afe0-6fef0ffa24fd)

### The latest adaptation of the sketch is for 48 I/O

The new sketch has seen an improvement to the User interface within JMRI. It has 6 banks of Pins allocations which start at pin 3 and work up A0

![Screenshot 2025-03-31 113421](https://github.com/user-attachments/assets/ad8076d5-878d-41d9-b445-dd52b02dbc91)

----

### 48 Output Sketch

The latest sketch under development builds on the 13 output example for the Arduino Nano. This allows for 140 actions to be taught to the various pins allocated to the Node. This has been split into 14 banks of 10 actions, which we feel makes it better than the 12 banks of 12 actions I had shown in a video during development.

![Screenshot 2025-04-06 051625](https://github.com/user-attachments/assets/84c0e837-e3c9-464e-b0e0-be5ff8456f80)

The sketch offers so many possibilities by changing the duration value and the rate value. These come into play when used with the following choices.

- Low pulls the pin low (0V), the parameters make no change
- High pushes the pin high (5V), the parameters make no change
- Flash alternates between low and high Parameter 1: sets how long the pin is high (100-25.5 sec) Parameter 2: sets how long the pin is low (100-25.5 sec)
- Double Strobe puts the pin high, then low, then high, and then low. Parameter 1: how long the first low is held (100-25.5 sec). Parameter 2: how long the second low is held (100-25.5 sec)
-Random alternates the pin between high and low. Parameter 1: a random period the pin in held high, between 20ms and 20min. Parameter 2: a random period the pin in held low, between 20ms and 20min. Note the random period is between the half and the whole of the chosen period.
Eg: if the chosen period is 30 sec, then the random periods will be between 25 sec and 30 sec. This should work well for house lights for example.
- Fire this uses two consecutive pins. It uses analogWtite to set the brightness of two LEDs attached to the pins. You may have to chose higher values to see an effect, as values below a threshold may not light the LED. Parameter 1: sets the randomness of the first pin of the pair. Parameter 2: sets the randomness of the second pin of the pair.




