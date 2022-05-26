## working
This ESP-ECU consists of an ESP module and a zigbee module (see hardware). The modules are via a serial port connected. The device has 2 radio's, one for wifi (the Esp) and one for zigbee (the cc25xx). 

The ESP_ECU is capable of communicating wireless (via Zigbee) with your APS inverters YC600, QS1 and DS3. Via this Zigbee channel it can collect values as to the working and yield of the inverter. These values are displayed in a webinterface and are broadcasted via Mosquitto. Therefore the device should be connected to your home network (wifi).
##Zigbee
The Zigbee network has several components, one is the 'coordinator' which is running on the zigbee module. The coordinator communicates 
* via serial (wired) with the ESP 
* and wireless with the inverters. 
At boot this coordinator is initialized with a series of zigbee commands, and should be running.

## polling
The Coordinator sends with a frequency of 5 minutes a data request to the inverter(s). The Inverter should answer with the data. This data is decrypted and recalculated by the system and displayed on the webpage.
 
