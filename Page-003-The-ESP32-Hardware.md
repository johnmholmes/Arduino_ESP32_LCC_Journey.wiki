## Page Updated 13 April 2025

### Introduction

While the Arduino Nano maybe able to cope with smaller layouts with less modules on the Can Bus. I decided to investigate the ESP32 as this is a much better suited MCU. it has built in Can and only needs two pins to connect a transceiver chip to the Can Bus network. It runs faster and has more memory as well. It also can be used with the MCP2515 or MCP2518fd modules.

- For people looking at using either the ESP32 or the Pi Pico using the built in Can controllers. Please be advised many of the transceiver modules being sold come with a 120 ohm resistor installed across the Can H & L terminals, Which means your Can Bus will end up running below the advised 60 ohms.
- This includes the M5Stack Mini Can and I know there are other Can transceiver the same.
- The cheap SN65hvd230 I have purchased from AliExpress are the same, However these are very easy to remove.

![IMG_4217](https://github.com/user-attachments/assets/db894c78-3a1d-4285-b838-880dd0553345)



#### Sensor Shield

This is the shield I will be using to allow me to connect various peripherals to the ESP 32.

![IMG_4149](https://github.com/user-attachments/assets/63c63ebf-c79f-4bef-af35-1f971d131167)

#### Pinout

The are various options for the GPIO pins as seen in this diagram. 

![esp32 IO pinout](https://github.com/user-attachments/assets/4e6b1e44-06d2-4da4-b148-b0a46a5e9666)


#### 2 servo 15 I/O Example

So we have been adapting the AVR version of the sketch to work on the ESP32, while this is still undergoing testing it is here to show you its possibilities. Depending on the DEV board you chose will depend on the pin configuration. I have decided to go with the following two pins for connecting the transceiver module. To try and keep commonality with M5STACK Atom we will use pins 32 for RX and pin 26 for TX. You can also see the pins I have gone with for initial testing of the module.

![Screenshot 2025-04-13 130050](https://github.com/user-attachments/assets/9441669b-89da-4d75-bd70-1d1f14db94d5)


