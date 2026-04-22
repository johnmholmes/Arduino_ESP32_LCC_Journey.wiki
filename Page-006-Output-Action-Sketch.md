## Page Edited 22 April 2026

### Introduction

We started to look at using actions mid 2025 using the Arduino Nano and the Mega. I also did a No Can version to start the porting for the ESP32. I now have a working Can bus version that allows 16 outputs which will allow for 60 different options to be chosen between the 16 pins. So uses may choose to have a pin that can have a large number of different values within the permitted parameter ranges.

We have set up the following option which come pre-configured when you first use the node.

* LOW This is ideal for turning off an output after it has ben used for one of the effects.
* HIGH This can be used for a simple on or off. You can also add a delayed for the pin to stay HIGH.
* Flash This is ideal for flashing the LEDs you can change the two parameters. Parameter 1: sets how long the pin is high (100-25.5 sec). Parameter 2: sets how long the pin is low (100-25.5 sec). The node comes with these values for action (2) Parameter 1 =10. Parameter 2 = 10.
Double strobe: puts the pin high, then low, then high, and then low. Parameter 1: how long the first low is held (100-25.5 sec). Parameter 2: how long the second low is held (100-25.5 sec). The node comes with these values for action (3) Parameter 1 = 2. Parameter 2 = 10.
* Random: alternates the pin between high and low. Parameter 1: a random period the pin in held high, between 20ms and 20min. Parameter 2: a random period the pin in held low, between 20ms and 20min. Note the random period is between the half and the whole of the chosen period.  Eg: if the chosen period is 30 sec, then the random periods will be between 25 sec and 30 sec. This should work well for house lights for example. The node comes with these values for action (4) Parameter 1 = 20. Parameter 2 = 20. action (5) comes with these values for action (4) Parameter 1 = 5. Parameter 2 = 3.
* Fire: this uses two consecutive pins. It uses analogWrite to set the brightness of two LEDs attached to the pins. You may have to choose higher values to see an effect, as values below a   threshold may not light the LED. Parameter 1: sets the randomness of the first pin of the pair. Parameter 2: sets the randomness of the second pin of the pair. The node comes with these values for action (6) Parameter 1 = 135. Parameter 2 = 16. action (7) comes with these values for action (4) Parameter 1 = 0. Parameter 2 = 0. These values turns off both the LEDs used.

* We would recommend that you take a note of these values for future reference when configuring your node. You may also wish to try different parameter setting to achieve other effects for your layout.

More details coming very soon