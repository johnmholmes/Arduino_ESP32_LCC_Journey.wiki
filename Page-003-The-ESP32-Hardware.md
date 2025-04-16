## Page Updated 13 April 2025

### Introduction

While the Arduino Nano maybe able to cope with smaller layouts with less modules on the Can Bus. I decided to investigate the ESP32 as this is a much better suited MCU. it has built in Can and only needs two pins to connect a transceiver chip to the Can Bus network. It runs faster and has more memory as well. It also can be used with the MCP2515 or MCP2518fd modules.

- For people looking at using either the ESP32 or the Pi Pico using the built in Can controllers. Please be advised many of the transceiver modules being sold come with a 120 ohm resistor installed across the Can H & L terminals, Which means your Can Bus will end up running below the advised 60 ohms.
- This includes the M5Stack Mini Can and I know there are other Can transceiver the same.
- The cheap SN65hvd230 I have purchased from AliExpress are the same, However these are very easy to remove.

![IMG_4217](https://github.com/user-attachments/assets/db894c78-3a1d-4285-b838-880dd0553345)



#### Sensor Shield

This is the shield I will be using to allow me to connect various peripherals to the ESP 32.

- Note the red arrow this jumper allows you to chose the voltage on the V rail. The options are 5 volt or 3.3 volt. I use the 3.3 volt to ensure we do not overload the GPIO pins in error.
- Now here is a word of caution you will no doubt think the SG90 require 4.8 volts to 7 volts to work. Under various test we have found that some seem to be happy to work at 3.3 volts. This has been tried using a variable power supply and we did not notice any significant speed or torque loss. I have tried a number of different brands from AliExpress so far which have worked for me. My guess is we do not really know what chips the manufactures are using for the devices.
- More testing is required to see if we can see any possible noise being picked up from other electrical interference form our model railway.

![shield 2](https://github.com/user-attachments/assets/b05aa510-12a8-44a9-9e4d-c1a476622305)


#### 2 servo 15 I/O Example

So we have been adapting the AVR version of the sketch to work on the ESP32, while this is still undergoing testing it is here to show you its possibilities. Depending on the DEV board you chose will depend on the pin configuration. I have decided to go with the following two pins for connecting the transceiver module. To try and keep commonality with M5STACK Atom we will use pins 32 for RX and pin 26 for TX. You can also see the pins I have gone with for initial testing of the module.

![Screenshot 2025-04-13 130050](https://github.com/user-attachments/assets/9441669b-89da-4d75-bd70-1d1f14db94d5)


