Page Updated 5/11/24

### Introduction

Welcome to my Arduino LCC Journey wiki, I first started to look into using OpenLCB in April 2024, after discovering the examples in the Arduino IDE library manager. The library was then at version 0.0.2. Here is a brief history showing the development of this library over the last few months.

----

### Version 0.0.2

I first started by looking at the example file OlcbBasicNode. and using the MERG CANUSB4 to interface the module to JMRI running on my PC. This was first documented by me in April 2024 in a short YouTube Video [here](https://youtu.be/L0j-5W70RMw). This gave the reason for looking at LCC as a possible LCB improvement for my Arduino based layout.

![version 0 0 2](https://github.com/user-attachments/assets/663d1331-acd0-4c37-88a0-16ffe5b75d00)

 - This highlighted an issue with the sketch which stopped it showing up within JMRI.
 - The next video [here](https://youtu.be/h11A7ldtA88) While it was disappointing at the time, David Harris took on board the issues, and was looking into the issues.
 - At that stage we did not know if it was our CANUSB4 or the sketch.
 - After hearing from Andrew Crosland of [Sprog LCC](https://www.sprog-dcc.co.uk/lcc) he confirmed it was a software issue.

In September 2024 I reached out to David again and was advised he had been working on various examples for servo. I asked if he could write a sketch for an Arduino Nano with 2 servo's and 8 I/O channels. This was done within a few days and he had released the next version of the Library 0.1.0 with my current ask.

----

### Version 0.1.0 

Released October the 2nd 2024 in this screen grab you can see the example changes made including the sketches you will be seeing in my videos and here on this WIKI.

![version 0 1 0](https://github.com/user-attachments/assets/1b15cabe-9769-46d8-9e02-193253773513)

- The first sketch can be seen on YouTube [here](https://youtu.be/0XoKKGhBk2Y) which is based on David's repository [here. ](https://github.com/openlcb/OpenLCB_Single_Thread) 

- The example sketches AVR2ServoNIO & AVR2ServoNIO_NoCan will only work correctly under version 0.1.0 and may need some attention for the next release 0.1.1

----

### Next Steps

This repository is to allow me to work with David, to document it use and to allow us to debug the example before the next official release.

- Initial test showed a couple of minor bugs which would need to be ironed out. (Completed)
- I needed to learn how to work with JMRI module configuration. (Progressing)
- Another bug was found in the sketch which effected the inputs. (Fixed)
- The plan is to make the sketch available for the MERG Arduino CAN shield, It has certain pins allocated for different use. (Frequency Change required)
- Possible changes to the user interface to use sliders for the servo.(Fixed in version 0.1.1)
- Possibly getting the slider to change the servo on the fly. (fixed in version 0.1.1)

----

### Version 0.1.1

We are waiting on the Arduino IDE to be updated to include this release 1/11/2024. You can see the extra examples now added.

![Screenshot 2024-11-01 140755](https://github.com/user-attachments/assets/3061d45f-5466-41e4-88ae-eea341ca254b)

----

### Future release

David is currently working on a different Can library, which mean we can alter a number of configurations for different available Can Modules. I am currently testing and reporting back my findings so we are happy before it goes out as an official release.