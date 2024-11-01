Page Updated 19/10/24

### Introduction

#### Version 0.0.2

Welcome to the Arduino LCC Journey wiki I first started to look into using OpenLCB in April 2024, after discovering the examples in the Arduino IDE library manager. At version 0.0.2 
- This was first documented in April 2024 in a short YouTube Video [here](https://youtu.be/L0j-5W70RMw). This gave the reason for looking at LCC as a possible LCB improvement for my Arduino based layout.
- The sketch I had shown in this video has since been removed as it had issues. 

![version 0 0 2](https://github.com/user-attachments/assets/663d1331-acd0-4c37-88a0-16ffe5b75d00)


#### Version 0.1.0

![version 0 1 0](https://github.com/user-attachments/assets/1b15cabe-9769-46d8-9e02-193253773513)

- The next video [here](https://youtu.be/h11A7ldtA88) While it was disappointing at the time, David Harris took on board the issues, and was looking into the issues. As of the 16/10/2024 we now have a sketch we have been testing and it is moving in the right direction.
- The current example from the Arduino IDE will be updated once further testing has been completed. A snippet of the sketch in action can be seen [here](https://youtu.be/0XoKKGhBk2Y)

### Goal For The First Project

In October 2024 I reached out to David again with a suggestion for an Arduino Nano sketch that would control 2 servos and give me access to 8 input or outputs. After a day or so David came back with a proposed sketch, which would do what I needed. REF [here ](https://github.com/openlcb/OpenLCB_Single_Thread) 

This repository is to allow me to work with David, to document it use and to allow us to debug the example before the next official release.

- Initial test showed a couple of minor bugs which would need to be ironed out. (Completed)
- I needed to learn how to work with JMRI module configuration. (Progressing)
- Another bug was found in the sketch which effected the inputs. (Fixed)
- The plan is to make the sketch available for the MERG Arduino CAN shield, It has certain pins allocated for different use.
- Possible changes to the user interface to use sliders for the servo.
- Possibly getting the slider to change the servo on the fly.