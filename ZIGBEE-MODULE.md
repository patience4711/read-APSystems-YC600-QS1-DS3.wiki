## firmware
We can use a cc2530 or cc2531. 
These modules should be flashed with the firmware that has been developped for this purpose.<br>
There are several ways to do this without the need for extra hardware. In the picture below we can see which pins are used for flashing and normal operations. The cc2531 has equivalents of these pins.<br>
![cc2530_pins](https://user-images.githubusercontent.com/12282915/172580177-e574e085-871b-4fb6-9f69-81ac3e9c3e38.jpg)
 
## flashing with ccloader
This is an arduino program that we can upload to an ESP. With the help of this program we can upload the firmware to our cc25xx.
Please google how to do this.
## flashing with flash_cc2531
The utility ****flash_cc2531**** can be installed on a Raspberry pi. Google to find out how to do this.
When flash_cc2531 is installed we connect the zigbee to the rpi according the diagram below.<br>
Now we can issue some commands to erase and flash the module.
When successfully flashed we reconnect the cc25xx to our ESP.
<br>
![flash_cc2530](https://user-images.githubusercontent.com/12282915/172373320-06acc766-a1fa-414e-9742-56bd9cf9901c.jpg)
## operation
Please note that for the normal operation the cc2530 should be wired according to the picture below. 
![WIRING_2530](https://user-images.githubusercontent.com/12282915/172577827-c96aa2fe-d580-446d-b47e-db14a9a10f64.jpg)
![WIRING_2531](https://user-images.githubusercontent.com/12282915/172581575-9e2bc5bd-6843-41d0-9668-412de65dbfd3.jpg)

