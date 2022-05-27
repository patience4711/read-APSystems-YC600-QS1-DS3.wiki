## building it
The whole device consists of an ESP8266 mcu (nodeMcu, ds2 or simular), a zigbee module (cc2530 cc2531), a power supply and some wires. You connect them together according to the diagram below. Optional you can connect an LED and a tactile button. This is convenient when you put the device in a housing. 
![ECU-SOLAR_WIRING](https://user-images.githubusercontent.com/12282915/170708991-3b9c21b3-252c-45c1-9f65-95220d7efa53.jpg) 
## The ESP 
This is the micro cpu that connects to the user via wifi, and to the Zigbee module via serial. All zigbee commands come from the ESP and are broadcasted by the zigbee radio module.

On the ESP a software is running which needs to be flashed to it. Use an ESP that is cleaned form wifi credentials and filesystem. Or a new one.
The software is packed in a binary file (e.g. ESP-ECU-9_4.bin). This file should be flashed on the ESP. How to do that is explained in a lot of articles on the web, there is also a manual in the readMe.txt. 
The software only needs to be flashed once. Future updates are very convenient via O.T.A. 
## The Zigbeemodule
This is the component that talks wireless to the inverter via Zigbee. It translates the serial commands from the ESP to a zigbee broadcast for the inverters and receives the answers.
Also on this component a software is running that should be flashed on it.
There are several ways to do this, see the internet. The most convenient way is to install a small program on a Raspberry PI, connect some wires betweeen the Raspberry and the ZB and run it.
 
## wiring
### cc2530 -> ESP<br>
p2 -> d8 <br>
p3 -> d7 <br>
vcc -> 3.3v <br>
gnd -> gnd <br>
rst -> d5 <br>
### cc2531 - > esp (not tested by me!) <br>
dd -> d8   
dc -> d7    
rst -> d5   
vcc -> 3.3V  
gnd -> gnd  
### cc2531 with debug cable
p01 -> d8<br>
p02 -> d7<br>
rst -> d5<br>
vcc -> 3.3V<br>
gnd -> gnd<br>
![minhw](https://user-images.githubusercontent.com/12282915/170528958-0b60453e-729c-41cb-9198-3b2f78780f35.jpg)