## registering
Your inverters have to be registered to the system. Open the page inverters, click add and fill up the relevant data.
The serial nr is important and has 12 characters. Check how many panels you have connected to the inverter. 
Now click save, the inverter will be saved and the ESP-ECU reboots. 
## pairing
The inverter must be binded (paired) to the Zigbee network. When you go back to the menu 'inverters' you can see which inverters are registered. In the status field you can also see if they are paired. When paired there is an id in this field, e.g. 0x12AB. 

To the left you'l see a button 'pair'. If you click this, the pairing process starts.<br>
Tip: You can open a second instance of the webinterface and go to the console. The pairing process is displayed there. Type 10;diag to see all info.
## polling
The automatic polling is done with an interval of 5 minutes. The coordinator sends a command to the paired inverter and gets an answer. This answer contains an amount of general values, like temperature, AC frequency and voltage. Furthermore the values per channel like dc voltage/current and generated energy. 
When we know the generated energy (Wh) in 5 minutes, the system calculates the power(W). The energy increases are stacked in a totalEnergy variable.
All these values are displayed in the webinterface.
## polling on demand
When the automatic polling is unchecked, you can poll manually. If you send http://ip_of_esp-ecu?POLL=0, inverter0 gets polled.
Or via a mosquitto message to the intopic '{"POLL":0}' to poll inverter 0.
## inverter resets
When the inverter gets not enough light it stops working. This can happen due to a solar eclipse or a very dark shower. Also during twilight this can happen on very cloudy days. And of course at sunset. If the inverter restarts when the lightconditions have improved, the energy value is reset to null.
Because the shown value of produced energy in the frontpage is the sum of all increases of this day, this value is still correct after an inverter reset.