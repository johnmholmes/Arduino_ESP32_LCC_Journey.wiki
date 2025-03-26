## Page updated 8/March/2025

----

#### Introduction

On my layout I want to use JMRI to control automation via scripting, for this to work I need to know when a train reaches a certain point on the layout. This allows me to change its speed or have other things happening on the layout.

#### Hardware used

Active infrared (IR) sensors send out and detect infrared light. They have two main parts: a small light (LED) that emits infrared and a receiver that detects it. When something gets close to the sensor, the infrared light bounces off the object and is picked up by the receiver. This helps the sensor know when something is nearby! Active IR sensors are often used in obstacle detection, like in model railways or robots that need to avoid obstacles.

The module we use has 3 terminals and has a trim pot for fine tuning. One issue we come across for model railway use is they do not work well with black object, or things moving at very fast speed. Most modellers run their trains at scale speeds so this in not an issue. A small amount of silver tape or white paint works well for my use.

![Screenshot 2025-02-20 114820](https://github.com/user-attachments/assets/01ca3ab2-ad21-42ad-b946-2e7b293b4afe)

I have also found the 5mm version works well for my OO layout and fits between the sleeps, I also add some black shrink wrap to limit sideways light bleed effecting the second LED.

#### Sketches

- I am currently setting up my layout with a number of 3Servo8IO nodes. You may wish to use one of the other sketches for your layout, however the 13 I/O sketch needs to be reworked to report correctly on JMRI start-up.
- I could add more I/O, but feel this will work for me.
- I set these pins for the IR Sensors as Inputs not Input-Pullup, as these module are not open collector type and the data pin supplies 0V to 5V to the Arduino data pins.
- To get these to report correctly in JMRI only on start-up it is important to start JMRI before powering up the LCC network. This is not required if you are not using JMRI to control the layout.
