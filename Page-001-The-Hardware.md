Page Updated 17/10/24

### Hardware used

I will be using the following items for this series.

- Arduino Nano clone ATmega368.
- Arduino Nano sensor shield.
- MCP2515 Can module.
- 2 SG90 servos.
- Various LEDs.
- 330 ohm resistors.
- Various button, or toggle switches.
- Dupont connectors.

### Connecting Arduino & Can module

The pins used for the CAN MCP2515 are as follows

- Pin 3 interrupts
- Pin 10 CS SS (Slave Select) (used to select the slave device, also known as CS or Chip Select)
- Pin 11 SI MOSI (Master Out Slave In)
- Pin 12 SO MISO (Master In Slave Out)
- Pin 13 SCK SCK (Serial Clock)
- It will require a 5v pin
- it will require a ground pin

![mcp2515](https://github.com/user-attachments/assets/ab8688b0-e6f4-4332-b23f-a52b0dbe9827)

This diagram was the way it was wired for my other projects however we need to move the Interrupt to pin 3 for this to work with our new sketch.

![Screenshot 2024-01-14 204600](https://github.com/johnmholmes/CANmINnOUT/assets/60571002/442db2ef-0728-4a93-8b8d-ca362ac17d92)
