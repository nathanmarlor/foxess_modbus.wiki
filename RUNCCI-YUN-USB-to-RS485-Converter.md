_NOTE: This page is linked to from the setup wizard. Do not remove or rename!_

# Summary

The [RUNCCI-YUN USB to RS485 Converter](https://www.amazon.co.uk/RUNCCI-RS485-Converter-Adapter-Window/dp/B07K3V381Z) is a very cheap RS485 to USB converter.

We're not sure what the capabilities of this device are, but we haven't had any reported issues.

<p align="center">
    <img src="https://user-images.githubusercontent.com/568104/231879484-5df49b8d-90d2-4813-b3a5-fc5f79def2de.png" width="30%"/>
</p>

# Connections

Connect the device to your inverter, [[see this guide|Modbus-Wiring-Guide]].



+ Power off, remove and dis-assemble the com connector
+ Take a suitable length of network cable and cut off the RJ-45 connectors on each end
+ Strip back a length of the outer sheath, taking care not to damage the cables inside
<img src="https://user-images.githubusercontent.com/63789168/235322881-bb601ca8-175a-495f-b7b9-12465ad87643.jpg" style="float:right;width:170">
+ Thread the network cable through the connector cap, grommet and body, taking care not to damage the CT clamp cable or connections
+ The cables are twisted pairs, each with a coloured wire and the same colour with a white stripe
+ Connect the orange wire to pin 3 of the com connector. This is RS-485-B
+ Connect the orange + white wire to pin 4 of the com connector. This is RS-485-A
+ Replace the com connector body, grommet and tighten the nut, taking care not to damage the CT clamp or RS-485 cables or connections
<img src="https://user-images.githubusercontent.com/63789168/235322894-2f5c1eb6-ede7-499a-9efd-7065d69ee22f.jpg" style="float:right;width:170">
+ At the other end, connect the orange wire to the RS-485 B input on the USB adatper
+ Connect the orange + white wire to the RS-485 A input on the USB adapter

Note: the pictures show the connections doubled up using orange and blue but you only need to connect the orange wires.

# Setup

Simply plug the device into a USB port on your Home Assistant host. The device will appear as /dev/ttyUSB0.