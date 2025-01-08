## Page Updated 8 January 2025

### Introduction

While the Arduino maybe able to cope with smaller layouts with less modules on the Can Bus. I decided to move over to the ESP32 as this is a much better suited MCU. it has built in Can and only needs two pins to connect a transceiver chip to the Can Bus network. It runs faster and has more memory as well.

#### Sensor Shield

This is the shield I will be using to allow me to connect various peripherals to the ESP 32.

![IMG_4149](https://github.com/user-attachments/assets/63c63ebf-c79f-4bef-af35-1f971d131167)

#### Pinout

The are various options for the GPIO pins as seen in this diagram. We need to setup 2 GPIO pins to connect our transceiver module.

![Screenshot 2025-01-08 073918](https://github.com/user-attachments/assets/10bb9682-8add-40ed-b71e-fd787ab31436)
