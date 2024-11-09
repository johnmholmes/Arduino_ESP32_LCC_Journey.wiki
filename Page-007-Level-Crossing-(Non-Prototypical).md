## Page updated 9/11/24

----

### Introduction

This will be based on the library version 0.1.0 to start with as the next release 0.1.4 has just arrived in the Arduino IDE library manager. 

- You can do this either with the AVR2ServoINO or AVR2ServoINO_NoCan sketches.
- To use the NoCan version you will need to follow this 5 minute [video}(https://youtu.be/0vJ36M38TVw)
- This will show some of the capabilities of this sketch.
- You will also need the latest test release 5.9.5 of JMRI Found on this [page](https://www.jmri.org/download/index.shtml) in the left hand column. clicking on the link and on the next page scrolling down the page you will find the version for your operating system. Make sure you read all of the notes before doing so. 

----

### Non Prototypical Crossing

This is not meant to be a prototypical crossing but just to showcase what could be possible. The Arduino Nano may not be the best MCU to use in this case.

----

### Hardware connections

![Screenshot 2024-11-09 131317](https://github.com/user-attachments/assets/f68022c5-ee69-4c75-9206-167ce7b79a28)


As per previous the following pins are used for the peripherals.
- Pin 4 Left LED
- Pin 5 Right LED
- Pin 6 Push button or toggle switch (It could be from any input source.)
- Pin 7 also connect to the Pin 6 Button or toggle switch (It could be from any input source.)
- Pin A4 for the servo
- Pin A0 MP3 Player
