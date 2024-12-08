## Page updated 8 December 24

----

## Library Version 0.1.6

With the release of 0.1.6 in December my examples work with the main library installed onto your PC with the Arduino IDE.

#### Basic setup

- So once you have installed the Arduino Firmware onto your Arduino Nano, and you have mounted your servo to your chosen mount. It is very important to ensure the servo is at its Mid Point. Also make a note of the com port the Arduino Nano is connected too, as this will be needed for JMRI configuration.
- Ensure you use a suitable power supply to power the Arduino Nano and the servo, I tend to use a 12 volt 5 amp main transformer, or an old power supply from a PC.
- Start JMRI and setup so that it uses the LCC Can via Gridconnect adapter, and ensure you have also set the Baud rate to match 115,200.

#### Can Node Sketch

To create a node that will be used on a CanBus system use the following sketch AVR2Servo8IO_Can. You will need to ensure JMRI is setup using version 5.9.6 and configure the connection in the drop down list to MERG Canusb.

#### Standalone Node Sketch

To use the node as a standalone module you do not need any of the Can Bus items, and just program using JMRI and a USB lead. Ensure you have the grid connect adaptor setup with JMRI preferences.

- This sketch could be used for single, crossover, or even 3 way turnout. each would require a different approach for the logic to give satisfactory results.
- The single turnout is by far simplest see below.
----

### Single Turnout Demonstration 

![Screenshot 2024-12-08 103516](https://github.com/user-attachments/assets/ac39a4fd-6868-43d4-93db-12bf503a4780)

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

We have limited the ranger for the speed from 5 to 50, 5 will move the servo very quickly and 50 is the slowest we feel is suitable not to interfere with other processes running on the node. You can decide how quick you want once installed on the layout.

![speed](https://github.com/user-attachments/assets/38bad3fa-9898-4dd3-9dd9-3c18bfd4e220)

#### Servo positions

You have 3 possible positions to choose from, the first time you use it they will be set to 90 degrees.

![positions](https://github.com/user-attachments/assets/7de1fde0-863a-4f16-9341-5b7493e43a71)

- The first thing I would suggest is starting with the closed position on servo 1 and slowly move the servo in one direction and then click on the more section and select trigger, this will move the servo slightly, then moving it back to 90 the servo will move as you are making the changes.
- for fine control once you have clicked on the slider you can use the keyboard arrow keys to make fine adjustments.
- Once set to 90 degrees fit the servo and mount to the baseboard, this should hold the turnout in its mid position.
- Next slowly adjust the closed position until you reach the desired position to give good contact between the two rails. This may require the slider to be moved right or left, depending on the orientation of the servo on your board.
- Next change to the thrown position tab and the click on more and choose trigger, this will take the servo back to 90 degrees.
- Then repeat the step to set the desired thrown position required to achieve the good contact between the two rails.
- These setting are automatically saved to EEprom and will be recalled on start up of the Arduino in the future.
- You can check both of the movements by changing the position tab and go to more and trigger the opposite position. 

This is the end of the servo setup next we need to setup an input to control the turnout movement.

### Control Movement of the servo

You have a number of ways of controlling the servo movement to achieve closed or thrown position. Toggle on off switch, momentary push button. These are the simplest ways of setting them up, however you could use various other methods such as infra-red sensor to automatically switch the turnout. I will only show the two first mentioned ways.

#### Toggle On Off switch

This is the easiest way of ensuring the turnout is set on start up to match it last position.

![input](https://github.com/user-attachments/assets/08659209-f4e9-4cbb-9252-87de01d38b23)

- Here you can see I have the tab for I/O 1 highlighted.
- I have given it a description of Pin 4.
- I have set the channel type as Input with pull-up.
- I have left the other 4 options set to 0 in this case.
- You will will see the event values for the On and Off events to the right of these you will see copy and paste buttons.
- select the copy button for the on event it will change to copied. Scroll up to the servo section, and we need to be in the closed position also labelled position 1. and you click on the paste button. you will then see the same as below.

![teach 1](https://github.com/user-attachments/assets/67a250e7-bc5f-495e-b4f8-b67724e449c9)

- You need to click on save changes at the bottom of the window.
- Now you need to go to the Off event for pin 4 and click on the copy button it will change to copied.
- Scroll up to the servo section and change to the thrown tab or position 3, and then click on the paste button.
- Click on save changes and you are all configured if you change your toggle switch it will now operate the turnout as required.
- You can close JMRI and run this a standalone module from now on.
- If over time you find the turnout needs adjustment restart JMRI and click on the node in the config node window and adjust as required.



#### Momentary push button

This only requires you to use a single push button connected to say pin 4 or I/O 1

![toggle turnout](https://github.com/user-attachments/assets/22dd725c-30fc-494f-be48-495e84b740c8)

- Changing the channel type to "Toggle with pull" you can use the same way of teaching as the above method.

Now when you press the button it will move from position to the other, This works well if you are going to use the Can Bus system as multiple buttons around the layout can operate one Turnout.

####  Add route LEDs

You can easily add route LEDs if you wished using pins 5 & 6 as outputs, the LEDs will need a suitable current limiting resistor.




