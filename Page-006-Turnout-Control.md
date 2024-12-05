## Page updated 5/December/24

----

## Library Version 0.1.5

With the release of 0.1.5 in November my examples work with the main library installed onto your PC with the Arduino IDE.

#### Basic setup

- So once you have installed the Arduino Firmware onto your Arduino Nano, and you have mounted your servo to your chosen mount. It is very important to ensure the servo is at its Mid Point. Also make a note of the com port the Arduino Nano is connected too, as this will be needed for JMRI configuration.
- Ensure you use a suitable power supply to power the Arduino Nano and the servo, I tend to use a 12 volt 5 amp main transformer, or an old power supply from a PC.
- Start JMRI and setup so that it uses the LCC Can via Gridconnect adapter, and ensure you have also set the Baud rate to match 115,200.

#### Can Node Sketch

To create a node that will be used on a CanBus system use the following sketch AVR2Servo8IO. You will need to ensure JMRI is setup using version 5.9.6 and configure the connection in the drop down list to MERG Canusb.

#### Standalone Node Sketch

To use the mode as a stand alone module you do not need any of the Can Bus items, and just program using JMRI and a USB lead. Ensure you have the grid connect adaptor setup with JMRI preferences.

- This sketch could be used for single, crossover, or even 3 way turnout. each would require a different approach for the logic to give satisfactory results.
- The single turnout is by far simplest see below.
----

### Single Turnout Demonstration 

I will just show this with the NoCan version as the configuration will be the same for each sketch version.

- Sketch being used AVR2Servo8IONoCan
- Single turnout with servo on pin A4
- Momentary push button / Toggle switch on Pin 4
- Route LEDs on pins 5 & 6
- There are a vast number of ways of mounting the servo to the turnout so I will just show the servo on a bench.
- Depending on the user decision on which type of turnouts they use, they may also want to have a frog juicer, which could also be controlled from this sketch with one of the delayed outputs. Some frog juicer will be triggered by a short circuit being detected so follow the sellers directions for use.
- Get started with the configuration of you node having followed the Basic setup from above.

#### Choose the Node

Opening the LCC Node configure from the LCC file tab then you will see your node connected as below.

![choose the node](https://github.com/user-attachments/assets/660533ee-f529-49f4-a2ec-ce8cf39d5c40)

#### Name change

Having picked your node from the list we now can start to customise its name. This for stand alone modules is not really important to do, however if you have a number of nodes attached to you layout and your PC it could help to pick the correct node in the future. You can have many connections to JMRI and it could be possible to use these standalone modules with JMRI for a small LCB using USB leads at a later date.

- You can change either of these boxes to what ever help you to remember each node going forward.
- Remember to write any changes you make to save it to the EEprom!

![node name](https://github.com/user-attachments/assets/9a5b64b8-c5d0-4a4f-8a9c-c5d282a898e1)

#### Speed Movement

We have limited the ranger for the speed from 5 to 50 5 will move the servo very quickly and 50 is the slowest we feel is suitable not to interfere with other processes running on the node.

![speed](https://github.com/user-attachments/assets/38bad3fa-9898-4dd3-9dd9-3c18bfd4e220)






