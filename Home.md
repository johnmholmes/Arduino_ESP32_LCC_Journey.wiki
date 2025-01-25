## Wiki Updated 25th January 2025

----
## Bug report email

johnmholmes@tiscali.co.uk

----

## Arduino Nano / ESP32 LCC Journey

----

### Bug highlighted which effects the servo speed change. 

We now have a working version which is still being tested. The speed change is working, but we are looking at some other possibilities which would enhance these sketches. If you wish to test them please report any issues you find so we can look into them.

----

### Introduction

Welcome to My Arduino Nano / ESP32 LCC Journey

After experimenting with CAN Bus and the CBUS protocol using an Arduino Nano paired with the MCP2515 CAN module, I discovered the OpenLCB Single Thread library available in the Arduino IDE library manager. At the time, the library was at version 0.0.2. Intrigued by its potential, I decided to give it a try.

However, I quickly encountered issues with my setup. To address these challenges, I reached out to Dr. David Harris, the library’s current maintainer. Dr Harris kindly agreed to investigate the issue I was experiencing. A few months later, I followed up with him and learned that he had been working on a new release featuring a variety of sketches tailored for different devices.

I specifically requested a simple Arduino Nano sketch that could control two servos while providing 8 input or output options. Within a few days, Dr. Harris shared a sketch for me to test. Although the sketch was still in its early development stages, I could already see its great potential.

----

#### Why the excitement

After the first few days of using the example supplied I quickly realised just how powerful a sketch this was. It could be used with very little knowledge of C/C++ programming. It also offered an expandable platform that you could build on with the addition of the MCP2515 Can module. I am still exploring how far I can take this, which will continue into 2025.

While it was initially meant for just working two turnouts and some signals on my layout. With the sketch being developed with more features I became a wear this was capable of controlling various animations on my layout.

----

#### My Role in the Project

In this project, I have taken on the role of testing various sketches and providing suggestions for their improvement. Along the way, I’ve also been learning how to create simple modules, some of which have been incorporated into the main library.

Additionally, I manage the creation of YouTube videos to promote the work that David and I are doing. These videos aim to showcase the project’s progress and help others get started with it. I also develop alternative, pre-made sketches tailored to specific microcontroller units (MCUs). These ready-to-use sketches enable the public to download them and follow a few simple steps to set up their own modules.

To make the process more accessible, all necessary steps and documentation will be included in the repository’s Wiki.

----

### Sketch History

#### Version 0.0.2

I first started by looking at the example file OlcbBasicNode. and using the MERG CANUSB4 to interface the module to JMRI running on my PC. This was first documented by me in April 2024 in a short YouTube Video [here](https://youtu.be/L0j-5W70RMw). This gave the reason for looking at LCC as a possible LCB improvement for my Arduino based layout.

![version 0 0 2](https://github.com/user-attachments/assets/663d1331-acd0-4c37-88a0-16ffe5b75d00)

 - This highlighted an issue with the sketch which stopped it showing up within JMRI. 
 - The next video [here](https://youtu.be/h11A7ldtA88) While it was disappointing at the time, David Harris took on board the issues, and was looking into the issues. (This may have been due to the interrupt pin used by me at the time.)
 - At that stage we did not know if it was our CANUSB4 or the sketch.
 - After hearing from Andrew Crosland of [Sprog LCC](https://www.sprog-dcc.co.uk/lcc) he confirmed it was a software/hardware issue.

![Screenshot 2024-11-09 105023](https://github.com/user-attachments/assets/a3e75d0c-a19c-4d07-af12-9be17606aa51)

In September 2024 I reached out to David again and was advised he had been working on various examples for servo. I asked if he could write a sketch for an Arduino Nano with 2 servo's and 8 I/O channels. This was done within a few days and he had released the next version of the Library 0.1.0 with my current ask.

----

#### Version 0.1.0 

Released October the 2nd 2024 in this screen grab you can see the example changes made including the sketches you will be seeing in my videos and here on this WIKI.

![version 0 1 0](https://github.com/user-attachments/assets/1b15cabe-9769-46d8-9e02-193253773513)

- The first sketch can be seen on YouTube [here](https://youtu.be/0XoKKGhBk2Y) which is based on David's repository [here. ](https://github.com/openlcb/OpenLCB_Single_Thread) 

- The example sketches AVR2ServoNIO & AVR2ServoNIO_NoCan will only work correctly under version 0.1.0 and may need some attention for the next release 0.1.3, and 0.1.4

----

#### Version 0.1.3 & 0.1.4

Released 7/11/24 in the Arduino IDE you can see the extra examples now added.

![Screenshot 2024-11-07 132614](https://github.com/user-attachments/assets/5e74eb61-9293-4947-9291-8966752cfe28)

- This version still has a bug in the basic sketch version of AVR2ServoINO when using the Can interface version. The fix for this is to swop the interrupt pin from pin 3 to pin 2.

----

#### 0.1.5 released 15/11/2024

![Screenshot 2024-11-15 204028](https://github.com/user-attachments/assets/c89a47b1-0423-46ea-911f-ef20aaa46c78)


