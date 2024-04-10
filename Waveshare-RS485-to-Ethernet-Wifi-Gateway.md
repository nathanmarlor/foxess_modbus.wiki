_NOTE: This page is linked to from the setup wizard. Do not remove or rename!_

# Summary

The [Wavehshare RS485 to Ethernet/Wifi Gateway](https://www.waveshare.com/rs485-to-wifi-eth.htm) is an RS485 to ModbusTCP converter which supports Ethernet and WiFi. Although widely recommended it has severe limitations (some of which can be mitigating by configuring it to use UDP, see below) and is more expensive than alternatives.

We do not recommend purchasing this device. However, it is DIN-rail mountable and tolerates a wide DC voltage input, which may offset the disadvantages. It will fit in a small Wylex 3-module enclosure with minor (non-destructive) modifications to the enclosure.

The instructions below are directly copied from the USR W610 guide but work for this device. 

**IMPORTANT: After making changes and clicking "Restart" in the setup pages, you will need to power-cycle the device.**

<p align="center">
  <img src="https://user-images.githubusercontent.com/568104/231866549-155a3fa0-e7a2-4296-b6ee-48bd8c2acac1.png" width="30%"/>
</p>

# Connections

Connect the device to your inverter, [[see this guide|Modbus-Wiring-Guide]].

Connect the "485A" connection in the inverter's connector to the "A" terminal on the W610's RS485 connector, and the "485B" connection to the "B" terminal.

# Setup

(Thanks to @StealthChesnut for figuring this out!)

1. Plug the USR-W610 into power wait 10-15 secs to for it to boot
2. Using a computer (or phone) with WiFi access search for and connect to the device's WiFi name. Normally USR-XXXX
3. Open a browser and navigate to http://10.10.100.254 (normally printed on the back of the device)
4. Enter Admin / Admin for the Username and Password
5. Click "English" in the top right to change to English
6. You now have the choice of whether you configure the device to connect to your WiFi network, or connect over Ethernet:

   a. To connect to your WiFi network:
      1. Under STA Interface settings, click Search and select your WiFi network
      2. Enter your WiFi password in the Pass Phase box and hit apply
      3. Under Mode Selection, select "STA Mode" and set "Data Transfer Mode" to "Modbus TCP<=>Modbus RTU" and click Apply
      4. Under STA Interface Setting, change "AP+STA" to "on" and click Apply
      5. Under Quick Configure, change "Wifi Mode" to "STA Mode". Make sure the WiFi network below correct and click Apply
      6. Under Device Management, click Restart
      7. Connect your computer / phone back to your home network

   b. To connect using an Ethernet cable:
      1. Connect an Ethernet cable to the Ethernet socket, and to your home network
      2. Under Ethernet Setting, change "Set the Ethernet work mode" to "WAN port" and click Apply
      3. Under Mode Selection, select "AP Mode" and set "Data Transfer Mode" to "Modbus TCP<=>Modbus RTU" and click Apply
      4. Under STA Interface Setting, change "AP+STA" to "off" and click Apply
      5. Under Device Management, click Restart
      6. Connect your computer / phone back to your home network
7. Using your router's device list or local ip scanner, find the ip address of the USR, which should now be on your home network
8. In your web browser, nagivate to http://\<W610's IP address\>
9. Enter Admin / Admin for the Username and Password
10. Under AP Interface Setting, change "Security Mode" from "Disable" to "WPA2-PSK", and set a Pass Phase in the box. This let the W610 host its own secured WiFi network, which you can connect to for troubleshooting
11. Under Application Setting, match the settings in the screenshot below. Click Apply after each section, then return by clicking Application Setting again (you don't need to restart the device until all parts are complete)

<img src="https://user-images.githubusercontent.com/568104/231873576-db4623ab-bdaa-43ef-81d4-1dcfe75367c1.png" alt="Settings" width="500px"/>

You now have the choice of whether to connect over TCP or UDP. **We strongly recommend using UDP**. The W610 is very slow to respond to queries when using TCP, but is reasonably fast with UDP. However, with UDP it sometimes struggles if multiple things try and query it at the same time, so you may need to use TCP in this case.

Whichever you choose, select the same option when setting up the device in Home Assistant.

If you have a firewall between your Home Assistant computer and the W610 you may need to specifically allow UDP packets through. 

To use UDP:

<img src="https://user-images.githubusercontent.com/568104/231874063-da48b886-d398-4a42-9e52-c654f2c2f867.png" alt="UDP settings" width="500px"/>

To use TCP:

<img src="https://user-images.githubusercontent.com/568104/231874148-5846fbd6-53e0-4ec0-ba5c-a184dee7d9e8.png" alt="TCP settings" width="500px"/>

Finally, disable "Socket B".

<img src="https://user-images.githubusercontent.com/568104/231874260-c8d7fc6a-d063-4162-9ed6-b35bbfe7cc7e.png" alt="Socket B settings" width="500px"/>

In Device Management, click Reset.
