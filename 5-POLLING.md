## Automatic polling
When in the settings 'autopolling is checked, the inverters are polled automatically with an interval of 5 minutes. The coordinator sends a command to the paired inverter and gets an answer. This answer contains an amount of general values, like temperature, AC frequency and voltage. Furthermore the values per channel like dc voltage/current and generated energy.<br>
We know the generated energy (Wh) in a period 5 minutes by subtracting the old polled energy value from the new one. From this 'energy increase' the power(W) is calculated. The energy increases are stacked in a totalEnergy variable. All these values are displayed in the webinterface.

## polling on demand
When the autopolling is unchecked, there is no automatic polling. You now can poll manually. If you send http://ip_of_esp-ecu?POLL=0, inverter0 gets polled. Or via a mosquitto message to the intopic '{"POLL":0}' to poll inverter 0.<br>

## polling rate
When you would like to poll in a higher frequency than once in 5 minutes, you could do this manually. This is however not recommended. High polling rates will give you no exra valuable information. It only causes stability problems in the zigbee module.