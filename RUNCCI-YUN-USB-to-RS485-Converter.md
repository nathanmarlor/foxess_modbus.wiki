_NOTE: This page is linked to from the setup wizard. Do not remove or rename!_

# Summary

The [RUNCCI-YUN USB to RS485 Converter](https://www.amazon.co.uk/RUNCCI-RS485-Converter-Adapter-Window/dp/B07K3V381Z) is a very cheap RS485 to USB converter.

We're not sure what the capabilities of this device are, but we haven't had any reported issues.

<p align="center">
    <img src="https://user-images.githubusercontent.com/568104/231879484-5df49b8d-90d2-4813-b3a5-fc5f79def2de.png" width="30%"/>
</p>

# Connections

[[See this guide|Modbus-Wiring-Guide]] and follow the instructions below when wiring:

+ Power off your inverter, remove the Meter/CT/RS485 connector and dis-assemble (use the blue H shaped tool supplied with your inverter), taking care not to damage the cable for your CT clamp
+ Take a suitable length of UTP network cable and cut off the RJ-45 connectors on each end
+ Thread the network cable through the Meter/CT/RS485 connector nut, seal and body
+ Strip the outer sheath back about 5cm from each end to expose the wires, taking care not to damage the cables inside
+ The cables are twisted pairs, each with a coloured wire and the same colour with a white stripe. Remove about 1cm of insulation from the orange and orange + white wires. You can fold or cut the remaining wires back to the sheath and tape them if you wish
+ Connect the orange wire to the 485B pin of the Meter/CT/RS485 connector (pin 4 for H1 inverter, pin 1 for H3 inverter)
+ Connect the orange + white wire to the 485A pin of the Meter/CT/RS485 connector (pin 3 for H1 inverter, pin 2 for H3 inverter)

<img src="https://user-images.githubusercontent.com/63789168/235322881-bb601ca8-175a-495f-b7b9-12465ad87643.jpg">

+ Replace the Meter/CT/RS485 connector body and seal and tighten the nut, taking care not to rotate or damage the CT clamp or RS-485 cables or connections
+ At the other end, connect the orange wire to the RS-485 B input on the USB adatper
+ Connect the orange + white wire to the RS-485 A input on the USB adapter
+ Connect the Meter/CT/RS485 connector and power up the inverter

<img src="https://user-images.githubusercontent.com/63789168/235322894-2f5c1eb6-ede7-499a-9efd-7065d69ee22f.jpg">


Note: the pictures show the connections for H1 doubled up using orange and blue but you only need to connect the orange wires.

# Setup

Simply plug the adapter into a USB port on your Home Assistant host. The device will appear as /dev/ttyUSB0 and will be configured as a serial modbus RTU connection.