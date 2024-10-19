### Introduction

Welcome to the Arduino LCC Journey wiki I first started to look into using OpenLCB in April 2024, after discovering the examples in the Arduino IDE library manager.
- This was first documented in April 2024 in a short YouTube Video [here](https://youtu.be/L0j-5W70RMw). This gave the reason for looking at LCC as a possible LCB improvement for my Arduino based layout.
- The sketch I had shown in this video has since been removed as it had issues. 
- The next video [here](https://youtu.be/h11A7ldtA88) While it was disappointing at the time, David Harris took on board the issues, and was looking into the issues. As of the 16/10/2024 we now have a sketch we have been testing and it is moving in the right direction.
- The current example from the Arduino IDE will be updated once further testing has been completed. A snippet of the sketch in action can be seen [here](https://youtu.be/0XoKKGhBk2Y)

### Goal For The First Project

In October 2024 I reached out to David again with a suggestion for an Arduino Nano sketch that would control 2 servos and give me access to 8 input or outputs. After a day or so David came back with a proposed sketch, which would do what I needed. REF [here ](https://github.com/openlcb/OpenLCB_Single_Thread) 

This repository is to allow me to work with David, to document it use and to allow us to debug the example before the next official release.

- Initial test showed a couple of bugs which would need to be ironed out.
- These got sorted, and I have been able to do some more testing of the module.
- I needed to learn how to work with JMRI module configuration.
- Another bug was found in the sketch which effected the inputs. This got resolved the next day by David.
- The plan is to make the sketch available for the MERG Arduino CAN shield, although I will not be testing this myself.