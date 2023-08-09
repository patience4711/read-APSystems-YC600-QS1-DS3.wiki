## SECURITY:
Since this software is public, it would be easy to hack. This is why we have the option to configure a security. This means that the access to configuration pages is prevented from outside our home network. Therefor the IP of the client is compared with that of the router. When there is a match (e.g. both have "192.168." (8 characters), the client is from inside. <br>

The securitylevel variable ( configurable via the wifi config portal) is used to configure the length of the first part that should match.<br> 
**example 1:** With a router IP starting with "172.30.1" and a client with "172.30.0.25" we can set the security level 7. Only "172.30." (the first 7 characters) match.<br> 
**Example 2:** With a router IP starting with "192.168.0" and a client with "192.168.0.234 you can set the security level to 9.<br>

This way you can figure out what number you should use, the higher the better. 
Now we can put it open to the world with more peace of mind. But use a strong password if you do. <br>
**note** the default value is 0, which means no security.

## SOFTWARE UPDATE:
The software on the ESP-ECU can be renewed 'over the air' (OTA). This works as follows: Be sure you downloaded the firmwarefile on a known location on your pc/laptop. Click <span class='kleur'>'settings'</span> and <span class='kleur'>'software update'</span>. At this page you can point to the firmware file and click 'update'.<br>

**Important:** After the reboot you should check all your settings, beacause when there are changes in the filesystem, the values can get corrupt. When this is the case and there is something wrong with the inverter files, it is adviced to erase them. In the console type 10;erase. Now check and re-save all the settings before adding your inverters again.<br>

Please note that this method only replaces the software on the ESP, not on the zigbee module.

## request data via http:
When you issue a link like ****http://ip_of_esp_ecu/get.Inverter?inv=0****, you get all data from inv0 in a json with the format: 
{"inv":0,"name":"BALKON","polled":true,"type":0,"serial":"408000158215","sid":"3A10","freq":50,"temp":30.5,"acv":229,"sq":34.9,"pw_total":210.4,"en_total":2.15,"dcv":[34,34.9,"n/e","n/e"],"dcc":[7.9,7.7,"n/e","n/e"],"pow":[106.6,103.7,"n/e","n/e"],"en":[1081.06,1064.31,"n/e","n/e"]}<br>
The numeric values are float. For inverters with 4 channels the other two chanels are added. 