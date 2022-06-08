## firmware
We can use a cc2530 or cc2531. 
These modules should be flashed with the firmware that has been developped for this purpose.<br>
There are several ways to do this without the need for extra hardware. In the picture below we can see which pins are used for flashing and normal operations. The cc2531 has equivalents of these pins.<br>
![cc2530_pins](https://user-images.githubusercontent.com/12282915/172583701-92576d9f-f4d2-4fdd-b491-e9a375babd54.jpg)
 
## flashing with ccloader
This is an arduino program that we can upload to an ESP. With the help of this program we can upload the firmware to our cc25xx.
Please google how to do this.
## flashing with flash_cc2531
The utility ****flash_cc2531**** can be installed on a Raspberry pi. Google to find out how to do this.
When flash_cc2531 is installed we connect the zigbee to the rpi according the diagram below.<br>
Now we can issue some commands to erase and flash the module.
When successfully flashed we reconnect the cc25xx to our ESP.
<br>
![flash_cc2530](https://user-images.githubusercontent.com/12282915/172584026-4dde58d8-e7a5-4ee5-b662-31b31ef234ec.jpg)

## operation
Please note that for the normal operation the cc2530 should be wired according to the picture below. 
![WIRING_25xx](https://user-images.githubusercontent.com/12282915/172582624-394adc5a-60b0-4143-a022-2814483333bf.jpg)


