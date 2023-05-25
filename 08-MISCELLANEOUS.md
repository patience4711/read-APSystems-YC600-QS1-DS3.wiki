## SECURITY:
Since this software is public, it would be easy to hack. Therefor a security level variable is introduced. This is used to decide whether a client is inside the home network or outside. 
From outside, the configuration pages are not accessible and the menulink is hidden. Now we can put it open to the world with more peace of mind. But use a strong password if you do.<br>
**Example:** if your router's IP starts with "192.168." you can make the security level 8 because clients from inside will also have an IP with "192.168.".
This way you can figure out what number you should use, ( the higher the better). 

## SOFTWARE UPDATE:
The software on the ESP-ECU can be renewed 'over the air' (OTA). This works as follows: Be sure you downloaded the firmwarefile on a known location on your pc/laptop. Click <span class='kleur'>'settings'</span> and <span class='kleur'>'software update'</span>. At this page you can point to the firmware file and click 'update'.<br>
Please note that this method only replaces the software on the ESP, not on the zigbee module.

## request data via http:
When you issue a link like ****http://ip_of_esp_ecu/get.Inverter?inv=0****, you get all data from inv0 in a json with the format: {"serial":"408000158211","freq":0.00,"temp":0.00,"avc":0.00,"dcv0":0.00,"dcc0":0.00,"pow0":0.00,"en0":0.00,"dcv1":0.00,"dcc1":0.00,"pow1":0.00,"en1":0.00,"power":0.00,"energy":0.00}<br>
The numeric values are float. For inverters with 4 channels the other two chanels are added. 