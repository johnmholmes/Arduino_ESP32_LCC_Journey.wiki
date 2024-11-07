## Page updated 20/10/24

----

### Introduction

I would recommend that you copy my version and over write the example version from the IDE library example. By doing this you would only need to make two changes to the sketch, to make extra modules for yourself.

### Node ID

You will have to give every node you create a different ID number this is done in this line.

- // To set a new nodeid edit the next line
- #define NODE_ADDRESS  2,1,13,0,0,0x77

I have registered and I have my own unique node ID numbers from [OpenLCB](https://openlcb.org/knowledge-base/) this can be done free of charge and ensures we stay compliant with LCC standards. Every node has its own number, so if use it on someone else's layout it will not have a conflict with their modules.

in my case my value range is 5,1,1,1,0x8E,* which will give me potentially 255 node Ids.

### Reset EEPROM

This section of code will need to be changed after initial uploading of the sketch to the Arduino Nano.

- /* To Force Reset EEPROM to Factory Defaults set this value t0 1, else 0.
   Need to do this at least once. (On first setup of any module set to 1 upload and 
  then change to 0 JH)
*/
- #define RESET_TO_FACTORY_DEFAULTS 1 // Set to 0 

