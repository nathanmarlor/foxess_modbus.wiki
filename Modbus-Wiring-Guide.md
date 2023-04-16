TODO...

On the bottom of your FoxESS inverter is a large connector.

![image](https://user-images.githubusercontent.com/568104/232339014-ed8c4815-8644-44d6-a4a7-8827438990c8.png)

This has many smaller pins inside of it. Two of the pins are for the CT clamp, which should already be attached. Two of the remaining pins are for an RS485 connection, which lets you communicate directly with the inverter using Modbus. If you wire these pins to a Modbus to USB or Modbus to Ethernet adapter, this lets Home Assistant fetch data from your inverter, and even write some settings back to it.

