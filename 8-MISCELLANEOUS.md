## SOFTWARE UPDATE:
The software on the ESP-ECU can be renewed 'over the air' (OTA). This works as follows: Be sure you downloaded the firmwarefile on a known location on your pc/laptop. Click <span class='kleur'>'settings'</span> and <span class='kleur'>'software update'</span>. At this page you can point to the firmware file and click 'update'.

## sending data via Mosquitto:
You should enable mosquitto in the the mosquitto page. In the infopage you can check the state of mosquitto (should be connected).

The results of the polling are sent via Mosquitto. If your out topic is 'domoticz/in', the mosquitto message will have the form {"inv_serial" : "xxxxxxxxxxxx","idx" : xxx, "nvalue" : 0,"svalue" : "90;2975.00"} so it contains also the idx of the inverter. This idx is used by Domoticz to identify the device.
If you have a topic other than domoticz/in, the mqtt json will be: {"inv_serial":"123456789012","temp":"12,3","p0":"123","p1":"123","p2":"123","p3":"123","energy":"345"}   
