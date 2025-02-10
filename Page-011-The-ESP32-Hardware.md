## Page Updated 7/Feb/25

### Introduction

While the Arduino maybe able to cope with smaller layouts with less modules on the Can Bus. I decided to investigate the ESP32 as this is a much better suited MCU. it has built in Can and only needs two pins to connect a transceiver chip to the Can Bus network. It runs faster and has more memory as well. It also can be used with the MCP2515 or MCP2518fd modules.

#### Sensor Shield

This is the shield I will be using to allow me to connect various peripherals to the ESP 32.

![IMG_4149](https://github.com/user-attachments/assets/63c63ebf-c79f-4bef-af35-1f971d131167)

#### Pinout

The are various options for the GPIO pins as seen in this diagram. 

![esp32 IO pinout](https://github.com/user-attachments/assets/4e6b1e44-06d2-4da4-b148-b0a46a5e9666)

We need to setup 2 GPIO pins to connect our transceiver module.

If we are using the SN65HVD230 3.3 volt transceiver the default pins are

- RX = pin 4 on the ESP32
- TX = Pin 5 on the ESP32

When using the ESPCan.h library which is part of David's OpenLCB_Single_thread library.

These will need to be the other way around on the transceiver module IE RX to TX and TX to RX.





