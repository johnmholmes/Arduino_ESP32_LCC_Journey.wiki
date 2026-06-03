## Page Being reworked June 2nd 2026

Please come back in the next few days as I produce the new details.

## Introduction

I have selected the ESP32 Dev 1 30 pin, as the main microcontroller and the SN65VHD230 as the CAN transceiver.
With this decision made, I’ve started adding the new nodes to the layout. The current firmware version for this node is ESP32 Gen3_2servo24IO_frog_v2. It uses an MCP23017 16-channel I/O expander to provide additional GPIO.
Since switching to the ESP32, I have also relocated the CAN RX and TX pins. This change was made to improve accessibility and simplify wiring to the eight native ESP32 I/O pins.

### Pin Allocations

These are final pin allocations on the standard Node from this repository.

#### Can Bus

The SN65VHD230 comes with a 120 Termination resistor on board, These need to be removed so you only have one 120 ohm resistor at each and of the bus.

* Can RX Pin D15 to RX pin on the Can module.
* Can TX Pin D2 to TX pin on the Can module.

#### i2c 

The ESP32 Dev 1 uses two pins for the i2c There two sets of pins for i2c on the sensor shield I use.

* SDA pin is Pin D21.
* SCL pin is Pin D22.
* We use 3.3 volts from the shields and GND.

#### Native Servos

The current firmware supports two servos, with the possibility of expanding this number in the future.
Important note on power: SG90 and MG90 servos must be powered from a 5V supply, not the 3.3V rail from the shield. The shield’s voltage regulator is only capable of supplying up to 800 mA. Since servos can draw significantly more current (especially during start-up or under load), powering them directly from the shield may cause voltage drops and brownouts on the ESP32.

* Servo 1 is on Pin D32.
* Servo 2 is on Pin D33.

#### 8 Native IO

The firmware allows for 8 pins to be configure as either inputs or outputs with different functionality. These are split with 4 on the lefthand side of the shield and 4 on the righthand side.

Left pins
* Pin D16
* Pin D17
* Pin D18
* Pin D19

Right pins
* Pin D14
* Pin D27
* Pin D26
* Pin D25

## Suggested Hardware To Use

There are a lot of ESP32 variants available which this software could be adapted to work with. However I would recommend the following items to achieve a positive experience when you start off.

### ESP32 DEV 1 Sensor shield

These shield make it easy to break out the various general purpose inputs and outputs. It allows for various ways to power the ESP32 from either USB leads at 5 volts, or by the 2.1 power jack this requires from 6 or 7 volts to a maximum of 12 to 16 volts depending on the manufactures specifications. As I mentioned above it does have a maximum current output of about 800 milliamps. So you need to consider how you will power the various sensors, or servo. 

<img width="675" height="532" alt="Dev 1 shield" src="https://github.com/user-attachments/assets/ebc71404-9155-48bb-bc5a-def18e80ed20" />

* The yellow jumper is import to take note of its position before using the device. It allows for the V rail on the 3 way header for the end user to set this as either 3.3 volts or 5 volts.
* The ESP32s GPIO are 3.3 volt tolerant only so using 5 volts will cause damage to you ESP32 pin.
* Just behind the 2.1 power jack you can see the 2 rows of 4 Dupont headers marked D22,D21,VCC,and Ground. This is what we use to breakout the i2c for our MCP23017 GPIO expander. 







