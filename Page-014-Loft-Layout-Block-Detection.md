Page updated 26 Dec 2025

After a lot of deliberation I have started to rework the block detection, from the original Arduino Mega CMRI node to three Arduino Nano LCC nodes. Each node will report the status changes for 12 blocks. While I could have used a ESP32 with a MCP23017 GPIO expander, I decided the extra pins would make the wiring very congested.