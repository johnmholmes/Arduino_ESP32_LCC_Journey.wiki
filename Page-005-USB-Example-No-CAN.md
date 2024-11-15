## Page updated 15/11/24

----

### Update note

With the latest release of the main library, we now have only one version of the sketch, however this can be used with any of the versions here on my repository. all you need to do is uncomment the line as shown in the video.

### Introduction

After learning about the NO CAN part of the sketch, I was excited to explore it further. I believe it could bring great benefits for creating standalone modules on home layouts. By using the pre-configured sketch, you can set up simple animations through JMRI, which allows you to configure them via the LCC interface. All you need is a USB cable to connect the Arduino Nano to your PC running JMRI.

Keep in mind, you’ll need JMRI version 5.9.5 or higher, running at least Java 11. There’s some confusion about whether Java 17 is required, but I am using Java 11 for these tests.

### Setup Required For No Can

To be able to use the sketch with NoCan you will need to follow this short [video.](https://youtu.be/0vJ36M38TVw)

While this is the start of another project for a LCC level crossing I will slowly try to work through it. 

### LCC Turnout control

For this I will be using the 2Servo8IO

### LCC Level Crossing

- This project will start with the original sketch AVR2Servo8IO 

- Once the next official release is available I may move over to the AVR2ServoNIO_toggle sketch once we are happy with testing of it.

Since the first video for this project I then released another video to share how to download David's original repository as this fixed a few items that needed to be resolved. see this [video.](https://youtu.be/fHstqE0uFKg)

- This is not meant to be prototypical but just to show what could be done with this sketch. As the original sketch was created for me to control a pair of turnouts and a few inputs and outputs.