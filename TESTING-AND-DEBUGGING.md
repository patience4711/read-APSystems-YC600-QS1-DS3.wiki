Via the console we can do various tests and watch the debug info on the screen.
## zigbee commands
The zigbee commands have the following format:
* byte 1        FE
* byte 2        length of the data
* byte 3 and 4  the command
* byte 5 --->   the data
* last byte(s)  checksum 

## 10;DIAG
if you issue this command, the console shows extended debug output. The answer = 'set diagnose to 1'.
## Zigbee loopback
To test if the zigbee module is correctly wired, we can issue a zigbee command like '10;zbt=2710AABBCC'. The console shows:
* going to send a teststring, len=17
* sendCmd = FE032710AABBCCE9
* answer FE036710AABBCCA9
In this case the data sent (AABBCC) was returned, so the serial communication is correct.
## polling
We can try to poll manually to see the issued command and the extracted inverter data.
If we want to poll inverter 0 we issue '10;poll=0'



