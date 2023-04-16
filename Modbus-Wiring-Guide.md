TODO...

On the bottom of your FoxESS inverter is a large connector.

![image](https://user-images.githubusercontent.com/568104/232339125-34d1e046-f667-40db-bbb7-6eccb04db99a.png)

This has many smaller pins inside of it. Two of the pins are for the CT clamp, which should already be attached. Two of the remaining pins are for an RS485 connection, which lets you communicate directly with the inverter using Modbus. If you wire these pins to a Modbus to USB or Modbus to Ethernet adapter, this lets Home Assistant fetch data from your inverter, and even write some settings back to it.

