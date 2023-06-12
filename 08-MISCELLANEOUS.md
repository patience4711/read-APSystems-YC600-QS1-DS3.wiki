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
When you issue a link like ****http://ip_of_esp_ecu/get.Inverter?inv=0****, you get all data from inv0 in a json with the format: {"serial":"408000158211","freq":0.00,"temp":0.00,"avc":0.00,"dcv0":0.00,"dcc0":0.00,"pow0":0.00,"en0":0.00,"dcv1":0.00,"dcc1":0.00,"pow1":0.00,"en1":0.00,"power":0.00,"energy":0.00}<br>
The numeric values are float. For inverters with 4 channels the other two chanels are added. 