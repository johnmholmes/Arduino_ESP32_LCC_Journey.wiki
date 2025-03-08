Page Updated 28/Feb/2025

## Introduction.

This layout is non-prototypical and originally started as an experiment to see what could be achieved on a limited budget using the Arduino ecosystem. It continues to evolve as I develop new skills and explore different techniques. My ultimate goal is to achieve full automation using JMRI, relying primarily on scripting rather than a dispatcher. This approach reduces the need for adding more extensive block detection, as outlined in the documentation for JMRI.

The locomotive stock consists mainly of second-hand models from the 1970s, including Hornby, Triang, and Lima, all of which have been modified for DCC operation. Traction power is provided via a DCC-EX command station.

The layout was originally set up using Arduinos mimicking commercial CMRI nodes. In this setup, JMRI acts as the master, regularly polling the nodes to check if any inputs have changed state. These changes are then reflected within JMRI.

I was particularly drawn to the ability to use CAN Bus with the Arduino system, which offered certain features I couldn’t easily replicate using CMRI. As a result, the latest version of the layout now operates with two distinct control buses.