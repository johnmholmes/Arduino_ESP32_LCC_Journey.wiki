## Page updated 10/11/24

----

### Introduction

The initial videos used the AVR2ServoNIO sketch. However, I needed to add a few features to improve its functionality. With David's help and the release of version 0.1.4 of the library, we reworked the original sketch. This updated version is now based on the current AVR2ServoNIOTCAN sketch. Additionally, the version in my repository includes another tweak, which should be included in the next full library release. This upcoming release may consolidate the current three versions into a single unified version.

----

### Non Prototypical Crossing

This is not meant to be a prototypical level crossing, but just to showcase what is possible with this sketch, which was originally designed for throwing turnout and working 2 aspect LED signals on my layout. The Arduino Nano has proven this is well capable of doing this in my opinion.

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

You could add a second servo and 2 extra LEDs if you wished to make it more realistic.
