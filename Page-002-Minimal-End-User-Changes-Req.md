## Page updated June 2026

----

### Introduction

The Gen2_2Servo24IO is the sketch that will be wildly used on my layout. This gives my the various options I need to control turnouts, spot detection, block detection, signals, level crossing, scenic animation, and also small mimic panels. We do need to change two lines of code to be able to use the sketches on a layout.

----

### Config.h tab

You will need to click on the Config.h tab to access the two lines of code that need minor changes.

<img width="1920" height="1020" alt="Screenshot 2026-04-18 210320" src="https://github.com/user-attachments/assets/bf4ad276-9178-4059-a504-5210b819ba71" />

----

### Node Id number

Line number 19 is currently populated with my personal use address range. You will need to use you own personal range, these can be obtained from   [OpenLCB website](https://registry.openlcb.org/requestuniqueidrange)

You can see the node id use Hexadecimal format in my case 5,1,1,1,0x8E,0x07 the first 4 number could be written as 0x05,0x01,0x01,0x01 the compiler with work with both ways. However when it comes to using letters you will need to use Hex for it to work.

### Reset to factory defaults

Line 23 (Note the line number might change!) you will need to change the value of 1 after you have uploaded the sketch to the ESP32 for the first time. This is used to setup the various EEprom setting. after the upload completes you change the value to 0 and upload again. This is the Arduino Ide finished with.

----
