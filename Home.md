## Page Updated 15/11/24

----

## Arduino Nano LCC Journey

----

### Introduction

Welcome to my Arduino LCC Journey, I first started to look into using OpenLCB/LCC in April 2024, after discovering the examples in the Arduino IDE library manager. The library was then at version 0.0.2. Here is a brief history showing the development of this library over the last few months.

----

### Why the excitement

After the first few days of using the example supplied I quickly realised just how powerful a sketch this was. It could be used with very little knowledge of C/C++ programming. It also offered an expandable platform that you could build on with the addition of the MCP2515 Can module. I am still exploring how far I can take this, which will continue into 2025.

### Version 0.0.2

I first started by looking at the example file OlcbBasicNode. and using the MERG CANUSB4 to interface the module to JMRI running on my PC. This was first documented by me in April 2024 in a short YouTube Video [here](https://youtu.be/L0j-5W70RMw). This gave the reason for looking at LCC as a possible LCB improvement for my Arduino based layout.

![version 0 0 2](https://github.com/user-attachments/assets/663d1331-acd0-4c37-88a0-16ffe5b75d00)

 - This highlighted an issue with the sketch which stopped it showing up within JMRI. 
 - The next video [here](https://youtu.be/h11A7ldtA88) While it was disappointing at the time, David Harris took on board the issues, and was looking into the issues. (This may have been due to the interrupt pin used by me at the time.)
 - At that stage we did not know if it was our CANUSB4 or the sketch.
 - After hearing from Andrew Crosland of [Sprog LCC](https://www.sprog-dcc.co.uk/lcc) he confirmed it was a software/hardware issue.

![Screenshot 2024-11-09 105023](https://github.com/user-attachments/assets/a3e75d0c-a19c-4d07-af12-9be17606aa51)

In September 2024 I reached out to David again and was advised he had been working on various examples for servo. I asked if he could write a sketch for an Arduino Nano with 2 servo's and 8 I/O channels. This was done within a few days and he had released the next version of the Library 0.1.0 with my current ask.

----

### Version 0.1.0 

Released October the 2nd 2024 in this screen grab you can see the example changes made including the sketches you will be seeing in my videos and here on this WIKI.

![version 0 1 0](https://github.com/user-attachments/assets/1b15cabe-9769-46d8-9e02-193253773513)

- The first sketch can be seen on YouTube [here](https://youtu.be/0XoKKGhBk2Y) which is based on David's repository [here. ](https://github.com/openlcb/OpenLCB_Single_Thread) 

- The example sketches AVR2ServoNIO & AVR2ServoNIO_NoCan will only work correctly under version 0.1.0 and may need some attention for the next release 0.1.3, and 0.1.4

----

### Next Steps

This repository is to allow me to work with David, to document it use and to allow us to debug the example before the next official release.

- Initial test showed a couple of minor bugs which would need to be ironed out. (Completed)
- I needed to learn how to work with JMRI module configuration. (Progressing)
- Another bug was found in the sketch which effected the inputs. (Fixed)
- The plan is to make the sketch available for the MERG Arduino CAN shield, It has certain pins allocated for different use. (Fixed with AVR2ServoNIOTCAN)
- Possible changes to the user interface to use sliders for the servo.(Fixed in version 0.1.1)
- Possibly getting the slider to change the servo on the fly. (fixed in version 0.1.3)(Bug reported and a fix maybe sorted in JMRI 5.9.6 test release)

----

### Version 0.1.3 & 0.1.4

Released 7/11/24 in the Arduino IDE you can see the extra examples now added.

![Screenshot 2024-11-07 132614](https://github.com/user-attachments/assets/5e74eb61-9293-4947-9291-8966752cfe28)

- This version still has a bug in the basic sketch version of AVR2ServoINO when using the Can interface version. The fix for this is to swop the interrupt pin from pin 3 to pin 2.

----

### 0.1.5 released 15/11/2024

![Screenshot 2024-11-15 204028](https://github.com/user-attachments/assets/c89a47b1-0423-46ea-911f-ef20aaa46c78)


