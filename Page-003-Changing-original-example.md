Page updated 20/10/24

### Introduction

To work with this version of the sketch a number of lines will need to be changed to make it work from the original library version. Some of these change may get merged into the original library in the future.

### Node ID

You will have to give every node you create a different ID number this is done in this line.

- // To set a new nodeid edit the next line
- #define NODE_ADDRESS  2,1,13,0,0,0x77

I have registered and I have my own unique node numbers from [OpenLCB](https://openlcb.org/knowledge-base/) this can be done free of charge and ensures we stay compliant with LCC standards. Every node have its own number so if put on someone else's layout it will not have a conflict.

in my case my value range is 5,1,1,1,0x8E,* which will give me potentially 255 node Ids.

### Reset EEPROM

This section of code will need to be changed after initial uploading of the sketch to the Arduino Nano.

- /* To Force Reset EEPROM to Factory Defaults set this value t0 1, else 0.
   Need to do this at least once. (On first setup of any module set to 1 upload and 
  then change to 0 JH)
*/
- #define RESET_TO_FACTORY_DEFAULTS 1 // Set to 0 

