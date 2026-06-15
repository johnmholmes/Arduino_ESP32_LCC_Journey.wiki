## Page Being reworked June  2026

Please come back in the next few days as I produce the new details.

## Introduction

I have selected the ESP32 Devkit 1 30 pin, as the main microcontroller and the SN65VHD230 as the CAN transceiver.
With this decision made, I’ve started adding the new nodes to the layout. The current firmware version for this node is ESP32 Gen3_2servo24IO. It uses an MCP23017 16-channel I/O expander to provide additional GPIO.
Since switching to the ESP32, I have also relocated the CAN RX and TX pins. This change was made to improve accessibility and simplify wiring to the eight native ESP32 I/O pins. While you could use the 2servo8IO sketch this has limited functionality compared to the Gen3 sketch with minimal cost increase.

### Pin Allocations

These are pin allocations on this Node.

<img width="1147" height="621" alt="pinout" src="https://github.com/user-attachments/assets/6d1d3c5c-6551-4359-97f8-2cfeaed4eec4" />

#### Can Bus

The SN65VHD230 comes with a 120 Termination resistor on board, These need to be removed so you only have one 120 ohm resistor at each and of the bus.

* Can RX Pin D15 to RX pin on the Can module.
* Can TX Pin D2 to TX pin on the Can module.

<img width="693" height="435" alt="sn65vhd230" src="https://github.com/user-attachments/assets/e4a8ec16-cd54-463a-b546-fb9e7ffcfb18" />

#### i2c 

The ESP32 Dev 1 uses two pins for the i2c There are two rows of pins for i2c on the sensor shield I use.

* SDA pin is Pin D21.
* SCL pin is Pin D22.
* We use 3.3 volts from the shields and GND.

<img width="663" height="652" alt="i2c   Can connections" src="https://github.com/user-attachments/assets/025cf30a-af54-4a18-b4d1-8ec6d7319da8" />

#### Native Servos

These can be used for turnouts if frog switching is not required, later version may off this feature. They can be used for simple animation that requires approximately 180 degrees of movement with 3 pre-set positions. There speed is limited to one speed for both servo.

Pin used on the shield for servo 1 is D32 this goes to the normally orange or white wire from the servo.  Servo 2 uses pin D33. The servos require a separate 5 volt 2 amp power supply to ensure proper servo movement and avoid noise being picked up from the DC or DCC track.  Servo wires if they have to cross the track should be crossed as close to 90 degrees as possible. Also servo leads should be limited to a maximum length of approximately 60 cm.

If there is interest I could expand the number of servo to 4.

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

There are a lot of ESP32 variants available which this software could be adapted to work with. However I would recommend the following items to achieve a positive experience when you start off. Here is my current hardware for this Node.

<img width="502" height="436" alt="rFiGc" src="https://github.com/user-attachments/assets/f86de3bb-de53-4ae3-a45b-08180c7dfcff" />

### ESP32 DevKit 1

This is sometime called the ESP32 Wroom but the newer versions are using a later chip which should still be around for the next few years. It also comes with various USB lead connections. The ESP32 DevKit V1 typically uses either the Silicon Labs CP2102 or the WCH CH340 as its USB-to-UART bridge chip. This chip is responsible for translating USB signals to serial communication for uploading code and serial monitoring.

* The are a number of bootstrap pins, however we have worked the sketch so these do not effect the ESP32 boot up sequence.
* It is important to understand the GPIO pins have a maximum current source of around 20 milliamps. So driving LEDs you will need to add a current limiting resistor to aim well below this figure.
* We use the built in Can controller for our Nodes, however we may add WiFi versions later on. WiFi does have the possibility of missing events so needs careful consideration when using it.

#### CH340 version

<img width="502" height="436" alt="ch340 version" src="https://github.com/user-attachments/assets/58d69846-7a1c-4d69-b1f1-a65fc4548688" />

#### CP2102 version

<img width="502" height="436" alt="cp2101 version" src="https://github.com/user-attachments/assets/988ddfb3-a65b-4aaa-8dd1-1810238e60a7" />


### ESP32 DEV 1 Sensor shield

These shield make it easy to break out the various general purpose inputs and outputs. It allows for various ways to power the ESP32 from either USB leads at 5 volts, or by the 2.1 power jack this requires from 6 or 7 volts to a maximum of 12 to 16 volts depending on the manufactures specifications. As I mentioned above it does have a maximum current output of about 800 milliamps. So you need to consider how you will power the various sensors, or servo. 

<img width="502" height="436" alt="Dev 1 shield" src="https://github.com/user-attachments/assets/ebc71404-9155-48bb-bc5a-def18e80ed20" />

* The yellow jumper is import to take note of its position before using the device. It allows for the V rail on the 3 way header for the end user to set this as either 3.3 volts or 5 volts.
* The ESP32s GPIO are 3.3 volt tolerant only so using 5 volts will cause damage to you ESP32 pin.
* Just behind the 2.1 power jack you can see the 2 rows of 4 Dupont headers marked D22,D21,VCC,and Ground. This is what we use to breakout the i2c for our MCP23017 GPIO expander. 







