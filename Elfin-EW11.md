_NOTE: This page is linked to from the setup wizard. Do not remove or rename!_

# Summary

The Elfin EW11/EW11A RS485 Modbus to WiFi connector is neat, cheap RS485 to WiFi converter.

They are also available under a number of other brands, including:

* Hyuduo Serial Device Server Rs485 to WiFi serial server
* AYNEFY WiFi Serial Server, RS485 zu WiFi Serial Server

<p align="center">
    <img src="https://user-images.githubusercontent.com/568104/235657484-9c3a3099-0d82-458d-b710-f7e1a1e71073.png" width="30%"/>
</p>

# Connections

To connect the device to your inverter, see the [[Modbus Wiring Guide|Modbus-Wiring-Guide]], but you should first follow the [setup steps](#setup) below.

The device has a single ethernet port that provides power and serial communication, it is typically supplied with an ethernet cable that branches to a reset button and a 4 block connector which has two lines for power and two for data transfer (A & B lines). Power demand is 5v and not exceeding 1A so it can be powered using a USB power adapter or the USB port on the inverter (where available). Wiring for the connector can be seen below. 

Fox H3 users can use Pin 8 and 5 for DC (+) and DC (-) connection.

![image](https://user-images.githubusercontent.com/114230187/236059506-dadfc22d-77d9-4086-a174-ad8317141b34.png)

For my installation I used a spare USB A cable I had, removed the end, cut a length to use the signal wires from and used the rest to wire in the usb cable as a power supply. I wired the signal wires as in the guide linked above, connecting A & B to 3/4 on the Inverter COM port. 

# Setup

Prior to connecting the device to the inverter start by configuring it with your Wifi network. Connect a power supply and the device should start up (a green light will appear on the ethernet port) in access point (AP) mode. An open wifi network will appear, connect to this. 

With your browser navigate to `10.10.100.254` - the default username and password is 'admin'. 

Click System Settings:
<img width="1275" alt="image" src="https://user-images.githubusercontent.com/114230187/236060790-7d4668d1-2a50-4889-9548-77a3595f4032.png">

You will need to update the mode to 'STA' to connect to your Wifi network, you can 'Scan' for your Wifi network on this page, once you've found it and setup the details save it. 
![image](https://user-images.githubusercontent.com/114230187/236060978-0fb52293-57b2-435b-b9bf-19a3e4d73529.png)

You will probably need to restart the device after this before it will connect, the restart command can be accessed under the 'Other' tab:
<img width="1087" alt="image" src="https://user-images.githubusercontent.com/114230187/236061172-244ab905-d38f-48b0-9ef7-d00e73b92946.png">

Check the device has connected to your network and for ease of administration it may be worth assigning it a static IP address, you may also want to restrict its access to just the LAN and not the wider internet. 

Configure the Communication Settings as follows:
<img width="1106" alt="image" src="https://user-images.githubusercontent.com/114230187/236061408-c01d2ea5-8499-480c-a59c-5ab99f62e796.png">

+Configure the Serial Settings as below; for **EW41**, set **Flow Control** to **Half Duplex** instead of **Disable**:
<img width="1106" alt="image" src="https://user-images.githubusercontent.com/114230187/236061532-b10f193a-dab3-415a-90ec-2e4f6dac3cb4.png">

After this the device should be ready to be connected to the Inverter. 


