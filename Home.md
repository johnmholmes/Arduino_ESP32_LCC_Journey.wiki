## Page updated June 2026

 - The pages within this wiki are being reworked to improve the content, so the page number will change over the next few weeks.

### Welcome to My DIY LCC/OpenLCB Journey


 - It is important for people finding this repository to understand, these examples are not final products in anyway. 

 - While they work for me you use them at your own risk. Care when working with electronic components is required. Reading datasheets is advisable to avoid damaging them. I am not a professional programmer or a electronic hardware professional. While I try to make sure I follow best practise. I am very happy for people to offer any suggestions or corrections they feel are needed.


So starting the journey in 2024 and after two years of experimenting, I have reached the stage at which I must now finalise my choices of nodes for my loft layout. I have decided to use the ESP32 Wroom 32 (30 pin version) for the micro-controller. While the Wroom is marked by Espressif marks this as not suitable for new projects. Most Wroom seem to be coming with a later version of the chip. For Can Bus connection I will be using the SN65VHD230 transceiver module. to allow for extra I/O connections I will use the MCP23017 modules. The sketch is built on Dr David Harris 2 Servo 8 I/O sketch, which I have made minor tweaks to suit my layout needs.

----

### My Layout

This layout is non-prototypical and originally started as an experiment to see what could be achieved on a limited budget using the Arduino ecosystem. It continues to evolve as I develop new skills and explore different techniques. My ultimate goal is to achieve full automation using JMRI, relying primarily on scripting rather than a dispatcher. This approach reduces the need for adding more extensive block detection, as outlined in the documentation for JMRI.

The locomotive stock consists mainly of second-hand models from the 1970s, including Hornby, Triang, and Lima, all of which have been modified for DCC operation. Traction power is provided via a DCC-EX command station. In my case I have used the Join feature to give me both outputs using the same DCC wave form. This allows me up to 4 Amps from the Geek Root motor shield.

The layout was originally set up using Arduinos mimicking commercial CMRI nodes. In this setup, JMRI acts as the master, regularly polling the nodes to check if any inputs have changed state. These changes are then reflected within JMRI.

I was particularly drawn to the ability to use CAN Bus with the Arduino eco-system, which offered certain features I couldn’t easily replicate using CMRI. As a result, the latest version of the layout now operates with two distinct control buses.

While LCC will work without a PC once the nodes have been configured, I plan to use a PC to run JMRI for control of automation using scripting.

#### PC to Can Bus Interface.

I am currently using the MERG Canusb4 to allow me to talk to all of the nodes over the Can bus network. These cost around £13 plus postage, You do need to join MERG to be able to purchase see the MERG website for details. https://merg.org.uk

 - There are a number of commercial solutions which do have the RJ45 connectors. 
 - Sprog LCC https://www.sprog-dcc.co.uk/lcc
 - RRC curKits https://www.rr-cirkits.com/

#### Spot Detection

I will use Infrared module detectors for spot detection, because the layout is in the loft I do not suffer from stray sun light effecting the IR sensors. These will get covered in a later page showing how I set them up within JMRI.

#### Block Detection

I use the MERG current block detectors as these kits are available at a competitive price.

-----

### Bug Reporting

[johnmarkholmes.jh@gmail.com](mailto:johnmarkholmes.jh@gmail.com)

----

### Prerequisites


Before using my examples, you’ll need to install the updated OpenLCB_Single_Thread library, as David has been actively enhancing it. This library contains many of the essential files required for LCC nodes to function properly. Additionally, ensure you have the latest release of JMRI, which is necessary for configuring the modules.

To stay updated on our progress, I recommend checking out my LCC playlist on my YouTube Channel

[LCC (Layout command control) DIY Nodes](https://www.youtube.com/playlist?list=PL2Mz1GBib5At-XhSuIbOVxOFNjhXl8YUz)




