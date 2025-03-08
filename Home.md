## Wiki Updated 25th Feb 2025

### My Layout

This layout is non-prototypical and originally started as an experiment to see what could be achieved on a limited budget using the Arduino ecosystem. It continues to evolve as I develop new skills and explore different techniques. My ultimate goal is to achieve full automation using JMRI, relying primarily on scripting rather than a dispatcher. This approach reduces the need for adding more extensive block detection, as outlined in the documentation for JMRI.

The locomotive stock consists mainly of second-hand models from the 1970s, including Hornby, Triang, and Lima, all of which have been modified for DCC operation. Traction power is provided via a DCC-EX command station.

The layout was originally set up using Arduinos mimicking commercial CMRI nodes. In this setup, JMRI acts as the master, regularly polling the nodes to check if any inputs have changed state. These changes are then reflected within JMRI.

I was particularly drawn to the ability to use CAN Bus with the Arduino system, which offered certain features I couldn’t easily replicate using CMRI. As a result, the latest version of the layout now operates with two distinct control buses.

----

### ESP32 Note

- For people looking at using either the ESP32 or the Pi Pico using the built in Can controllers. Please be advised many of the transceiver modules being sold come with a 120 ohm resistor installed across the Can H & L terminals, Which means your Can Bus will end up running below the advised 60 ohms.

----

### Bug report email

johnmholmes@tiscali.co.uk

----

### Bug highlighted which effects the servo speed change. 

- We now have a working version which is still being tested. The speed change is working, but we are looking at some other possibilities which would enhance these sketches. The 1 and 2 Servo version have the latest version of the sketch. Once testing is complete I will update the others.

----

#### Introduction

Welcome to My Arduino Nano / ESP32 LCC Journey

After experimenting with CAN Bus and the CBUS protocol using an Arduino Nano paired with the MCP2515 CAN module, I discovered the OpenLCB_Single_Thread library available in the Arduino IDE library manager. At the time, the library was at version 0.0.2. Intrigued by its potential, I decided to give it a try.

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

#### Prerequisites

Before using my examples, you’ll need to install the updated OpenLCB_Single_Thread library, as David has been actively enhancing it. This library contains many of the essential files required for LCC nodes to function properly. Additionally, ensure you have the latest release of JMRI, which is necessary for configuring the modules.

To stay updated on our progress, I recommend checking out my LCC playlist on YouTube

[YouTube LCC Playlist](https://studio.youtube.com/playlist/PL2Mz1GBib5At-XhSuIbOVxOFNjhXl8YUz)

----

#### Testing of sketches

As part of the testing process, this was carried out using a small demo plank. While it is not a full-scale layout test bed, it serves well as a proof of concept. In February 2025, I began adding modules to my loft layout. The first few modules will feature single-turnout versions of the sketch with 12 inputs or outputs, along with a 13-input/output node that will be integrated into my block detection system. This will replace an Arduino Mega CMRI node that recently failed after five years of operation. 

One challenge I’m facing is ensuring that input states are accurately reported within JMRI. Since LCC is designed to run independently once configured, we need to find a way to display this information correctly. We’re currently working on a 'start of day' setup to ensure my layout functions properly, as JMRI controls the train automation.

---- 

#### Wiki Pages

Please be mindful that this is a work in progress, so page may get changed to make the guide flow better in the future.




