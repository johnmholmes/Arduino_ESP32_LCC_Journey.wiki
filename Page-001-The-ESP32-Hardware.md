## Page Updated 18 April 2026

### Introduction

I decided to investigate the ESP32 as this is a much better suited MCU. it has built in Can and only needs two pins to connect a transceiver chip to the Can Bus network, I am using the SN65hvd230. The ESP32  runs faster and has more memory. It also can be used with the MCP2515 or MCP2518fd modules over SPI but needs more pins to be allocated.

- For people looking at using either the ESP32 or the Pi Pico using the built in Can controllers. Please be advised many of the transceiver modules being sold come with a 120 ohm resistor installed across the Can H & L terminals, Which means your Can Bus will end up running below the advised 60 ohms.
- This includes the M5Stack Mini Can and I know there are other Can transceiver the same.
- The cheap SN65hvd230 I have purchased from AliExpress are the same, However these are very easy to remove.

![IMG_4217](https://github.com/user-attachments/assets/db894c78-3a1d-4285-b838-880dd0553345)



#### Sensor Shield

This is the shield I will be using to allow me to connect various peripherals to the ESP 32.

- Note the red arrow this jumper allows you to change the voltage on the V rail. The options are 5 volt or 3.3 volt. I use the 3.3 volt to ensure we do not overload the GPIO pins in error, also to protect the SN65VHD230 transceiver module.
- Now here is a word of caution you will no doubt think the SG90 require 4.8 volts to 7 volts to work. Under various test we have found that some seem to be happy to work at 3.3 volts. This has been tried using a variable power supply and we did not notice any significant speed or torque loss. I have tried a number of different brands from AliExpress so far which have worked for me. My guess is we do not really know what chips the manufactures are using for the devices. However there maybe an issue with noise induction due to the reduced voltage. More testing is required to see if we can see any possible noise being picked up from other electrical interference form our model railway.

![lawl](https://github.com/user-attachments/assets/6d9b35da-5fbd-47f2-81f6-87b25ccc4f4d)

#### 2 servo 8 I/O Example

July 2025 had seen some progress on developing the ESP32 using the Can Transceiver module. The first test sketch has been added to the repository for Can Bus. It did high light we are limited to the number of pins we can use for Inputs/Outputs. 

- We have had to change the pins we had originally used for the Can transceiver, as we need to gain access to the i2c pins.
- This sketch is being tested and may have bugs
- The sketch also allow for you to alter the time between the EEPROM rewrites for the current servo positions.
- Servos use pins 32 and 33.
- Input/outputs use pins 16,17,18,19,14,27,26,25

![Screenshot 2026-04-06 222247](https://github.com/user-attachments/assets/74455eb6-fc65-49e0-9484-70867a27eddd)

- This does mean I may offer extra servos versions of the sketch in the near future.

#### JMRI Screen Grabs

Here you can see the change that allows you to set the time for the servo current position EEPROM saves. The value of 190 give approximately 30 minutes. Which is only recorded if the servo is now in a different position since the last time value check. 
- This value should give you over 5 years of continues use of the Node.

![servo save ](https://github.com/user-attachments/assets/6020a291-3f3e-4155-8c7b-43a2d0165961)

- The rest of the setting are as per the Arduino version of the sketch.

#### 2 servo 24 I/O Example

This sketch allows for the user to expand the number of inputs or output in a local area of the layout.

![IMG_4522](https://github.com/user-attachments/assets/89fba462-800b-484f-b0f8-a1e952574e2b)

The first difference to the previous sketch is the native pins have been named as can be seen here.

![native pins](https://github.com/user-attachments/assets/337fd326-34c5-4832-bde9-011d67a253cc)

Next you can see we have the MCP23017 two port banks.

![mcp port pins](https://github.com/user-attachments/assets/b42dcb75-9ae1-452a-a0df-3110186208af)

- These offer the same choices as the native pins

#### So what is next

The next version of the ESP32 journey is to work with the PCA9685 as well as the MCP23017. This will allow for more servos to added or use the PCA9685 for LED effects.







