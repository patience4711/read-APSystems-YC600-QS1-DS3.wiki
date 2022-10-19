## SOFTWARE UPDATE:
The software on the ESP-ECU can be renewed 'over the air' (OTA). This works as follows: Be sure you downloaded the firmwarefile on a known location on your pc/laptop. Click <span class='kleur'>'settings'</span> and <span class='kleur'>'software update'</span>. At this page you can point to the firmware file and click 'update'.<br>
Please note that this method only replaces the software on the ESP, not on the zigbee module.

## sending data via Mosquitto:
You should enable mosquitto in the the mosquitto page. You can do this by choosing an mqtt format. In the infopage you can check the state of mosquitto (should be connected).

The results of the polling are sent via Mosquitto. If your format is 1, the mosquitto message will have the form {"inv_serial" : "xxxxxxxxxxxx","idx" : xxx, "nvalue" : 0,"svalue" : "90;2975.00"} so it contains also the idx of the inverter. This idx is used by Domoticz to identify the device.<br>
Other formats are:<br>
format 2:{"inv_serial":"123456789012","temp":"12,3","p0":"123","p1":"123","p2":"123","p3":"123","energy":"345"} <br>
format 3: {"inv_serial":"408000158211","acv":226.2,"freq":50.0,"temp":18.0,"dcv":[36.8,37.0],"dcc":[4.3,3.0],"pwr":[123.4,123.5],"en":[174.35,178.44]}<br>
format 4: {"inv_serial":"408000158211","acv":226.2,"freq":50.0,"temp":18.0,"ch0":[dc-volt,dc-current,power,enenergy],"ch1":[37.0,3.0,123.5,178.44], totals[power, energy]}<br>
For inverters with 4 channels the other two chanels are added.

## request data via http:
When you issue a link like ****http://ip_of_esp_ecu/get.Inverter?inv=0****, you get all data from inv0 in a json with the format: {"serial":"408000158211","freq":0.00,"temp":0.00,"avc":0.00,"dcv0":0.00,"dcc0":0.00,"pow0":0.00,"en0":0.00,"dcv1":0.00,"dcc1":0.00,"pow1":0.00,"en1":0.00,"power":0.00,"energy":0.00}<br>
The numeric values are float. For inverters with 4 channels the other two chanels are added. 