## Wiki Updated 28th March 2026

----

### Introduction

Welcome to My Arduino Nano/ Mega / ESP32 LCC Journey

So after two years of experimenting, it has reached the stage at which I must now finalise my choices of nodes for my loft layout. To ensure the best possible out come, I will be using the ESP32 Wroom 32 for the micro-controller. I will also attach either a single MCP23017 or two depending on the particular locations requirements. I will use the SN65VHD230 transceiver module also.

I will be using the base sketch that David Harris created for me with minor tweaks to suit my hardware.

----

### My Layout

This layout is non-prototypical and originally started as an experiment to see what could be achieved on a limited budget using the Arduino ecosystem. It continues to evolve as I develop new skills and explore different techniques. My ultimate goal is to achieve full automation using JMRI, relying primarily on scripting rather than a dispatcher. This approach reduces the need for adding more extensive block detection, as outlined in the documentation for JMRI.

The locomotive stock consists mainly of second-hand models from the 1970s, including Hornby, Triang, and Lima, all of which have been modified for DCC operation. Traction power is provided via a DCC-EX command station.

The layout was originally set up using Arduinos mimicking commercial CMRI nodes. In this setup, JMRI acts as the master, regularly polling the nodes to check if any inputs have changed state. These changes are then reflected within JMRI.

I was particularly drawn to the ability to use CAN Bus with the Arduino system, which offered certain features I couldn’t easily replicate using CMRI. As a result, the latest version of the layout now operates with two distinct control buses.

-----

### Bug Reporting

[johnmarkholmes.jh@gmail.com](mailto:johnmarkholmes.jh@gmail.com)

----

### Prerequisites


Before using my examples, you’ll need to install the updated OpenLCB_Single_Thread library, as David has been actively enhancing it. This library contains many of the essential files required for LCC nodes to function properly. Additionally, ensure you have the latest release of JMRI, which is necessary for configuring the modules.

To stay updated on our progress, I recommend checking out my LCC playlist on YouTube

[LCC (Layout command control) DIY Nodes](https://www.youtube.com/playlist?list=PL2Mz1GBib5At-XhSuIbOVxOFNjhXl8YUz)




