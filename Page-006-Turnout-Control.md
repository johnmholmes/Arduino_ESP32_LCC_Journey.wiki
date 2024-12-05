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

We have limited the ranger for the speed from 5 to 50, 5 will move the servo very quickly and 50 is the slowest we feel is suitable not to interfere with other processes running on the node.

![speed](https://github.com/user-attachments/assets/38bad3fa-9898-4dd3-9dd9-3c18bfd4e220)

#### Servo positions

We have 3 possible positions we can choose, the first time you use it we will see all three are set to 90 degrees.

![positions](https://github.com/user-attachments/assets/7de1fde0-863a-4f16-9341-5b7493e43a71)

- The first thing I would suggest is starting with the closed position on servo 1 and slowly move the servo in one direction and then click on the more section and select trigger, this will move the servo slightly, then moving it back to 90 the servo will move as you are making the changes.
- for fine control once click on the slider you can use the keyboard arrow keys to make fine adjustments.
- Once set to 90 degrees fit the servo and mount to the baseboard, this should hold the turnout in its mid position.
- Next slowly adjust the closed position until you reach the desired position to give good contact between the two rails.
- Next change to the thrown position tab and the click on more and choose trigger, this will take the servo back to 90 degrees.
- The repeat the step to set the desired throw required to achieve the good contact between the two rails.
- These setting are automatically save to EEprom and will be recalled on stat up of the Arduino in future.
- You can check the movements by changing the position tab and go to more and trigger the opposite position. 

This is the end of the servo setup next we need to setup an input to control the turnout movement.








