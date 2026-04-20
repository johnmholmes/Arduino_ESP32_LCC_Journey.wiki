## Page Updated 20th April 2026

## Page to be changed for the ESP32 version

----

### Introduction

This sketch was the first one I showcased and has since inspired several alternatives within this repository. The goal is to keep it as user-friendly as possible. The use of SG90 servos makes it a great option for controlling various applications on the layout.

While this sketch has some limitations compared to newer versions developed since the last update, it remains a solid choice. One potential drawback is that each channel can only be assigned a single on or off event, which may not suit those who prefer not to use JMRI for layout control after configuration. However, once you experience the power of JMRI, you may reconsider and adopt this approach yourself.

----

## Arduino Nano Datasheet

This is the link to the [datasheet](https://docs.arduino.cc/resources/datasheets/A000005-datasheet.pdf)

----

### Hardware wiring

This diagram shows the current pins and the wire colours suggestion only.

![Screenshot 2024-11-09 123654](https://github.com/user-attachments/assets/2f685c4a-3361-4920-af79-bd027f45a485)


----

### Outputs

The Arduino Nano can supply only a small amount of current from its pins, so users must take care not to exceed its limits. Refer to the datasheet to avoid damaging your Arduino.

----


#### LEDs (light Emitting Diodes)

When driving LEDs, it may be best to use an inverted configuration—supplying 5V to the LED from the shield and using the GPIO pin to ground it when set to active low. However, a current-limiting resistor is still necessary to protect both the LED and the Arduino’s MCU from damage.

#### Servos

I use SG90 servos from AliExpress, and so far, they have worked well for me. However, different types are available, so be sure to choose the right ones for your needs.

To avoid issues, supply power to the Arduino shield through the 2.1mm power jack. Otherwise, you may experience the Arduino Nano resetting due to voltage drops from the USB connector. The shield includes an onboard voltage regulator, which should handle up to 1A, depending on the specific chip used by the manufacturer.

The sketch moves only one servo at a time while iterating through the for loops in the code, so power consumption should not be an issue.

![Screenshot 2024-11-05 143310](https://github.com/user-attachments/assets/b9fe23b6-38d9-4bca-b0c3-2dffc8756b74)

#### Relays

If you want to use a relay it will need to a suitable relay module which is capable of being driven by 5 volt logic, with opto-isolation

![Screenshot 2024-10-19 153840](https://github.com/user-attachments/assets/d391400a-a950-4f82-8fb5-452bc93afc26)

----

### Inputs

The Arduino pins can only sink a limited amount of current so ensure you understand these limits before doing so. Read the datasheet to avoid damaging your Arduino.

-----

#### Switch / Push buttons

You have the option to use the Arduino weak pull up resistors to hole the output pin at approximately 5 volts, and when you ground out the input pin this will cause the module to send out an event. You can use toggle switches or momentary push buttons, depending on what you are trying to control.

----

#### Infrared Senor

I use these modules for spot detection on my layout already. They have been tested already with a 3 servo version of this sketch already.

![Screenshot 2024-10-19 202100](https://github.com/user-attachments/assets/8b86e15c-88a4-443e-8b27-dc2175d10a4f)

----

#### Current detectors

I use the MERG DTC2 kits for block detection on my layout these will work well with this module.

![Screenshot 2024-10-19 202403](https://github.com/user-attachments/assets/b230fa1a-073a-4045-a3ef-a3f01ac7e6a4)

----

#### Diode Drop Detection

I have also been testing this kit from MERG for block detection.

![Screenshot 2024-10-19 202640](https://github.com/user-attachments/assets/d056eecb-2302-4802-965b-71611749ec47)


----

#### NCE BD20

For those who do not want to solder but use premade items the NCEBD20 is available form https://tonystrains.com/product/nce-5240205-block-detector-bd20

![Screenshot 2025-04-06 030629](https://github.com/user-attachments/assets/c8af43d7-c67f-4147-9bab-b21cf27af685)

----

#### cpOD Control Point Occupancy

This is another device commercial available from Model Railroad control systems https://www.modelrailroadcontrolsystems.com/cpod-control-point-occupancy-detector

![Screenshot 2025-04-06 030956](https://github.com/user-attachments/assets/11dafe1d-bd8a-4e64-a7f1-6b34aa2b55ed)

----
