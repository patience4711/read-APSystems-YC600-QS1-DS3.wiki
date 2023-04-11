# wifi
Sometimes the esp module does not want to connect to wifi. In the config portal it seems to connect and the blue led blinks 3 times but it still didn't connect. In general, if you cleanup the memory of your esp (e.g. flash something on it with the option 
erase flash and wifi settings, ( see the picture below ) and then reflash the ESP-ECU binary, it will work.

If not, you can first flash another program, for example a basic web server, with the wifi credentials hardcoded. If this connects, you can flash the ESP-ECU. This will then connect with the existing credentials.
<br><br>

![flashing](https://user-images.githubusercontent.com/12282915/231171452-e34cfefd-93d9-40df-b171-68b3ca78d9d7.jpg)
