_NOTE: This page is linked to from the setup wizard. Do not remove or rename!_

# Summary

The Waveshare RS485 TO ETH comes in two variations. It is a cheap but powerful industrial RS485 to ModbusTCP converter, which connects over Ethernet. It has no known limitations. 

- [Waveshare RS485 TO ETH (B)](https://www.waveshare.com/wiki/RS485_TO_ETH_(B)) requiring your own power supply.
    - You will need to source your own power supply (9V-24V). An easy option is to use a DC-DC Ultra slim Industrial DIN rail converter like the [Mean Well HDR-15-24](https://www.meanwell-web.com/en-gb/ac-dc-ultra-slim-din-rail-power-supply-input-range-hdr--15--24).
- [Waveshare RS485 TO POE ETH (B)](https://www.waveshare.com/wiki/RS485_TO_POE_ETH_(B)) using power-over-ethernet.
    - 802.1af/at 48v active auto-sensing. It is not Passive 24v PoE!

<p align="center">
  <img src="https://user-images.githubusercontent.com/4704172/230366715-6557b754-9906-4a53-a716-0d0bcbfad8ad.png" width=30% height=30%>
</p>

Here you can find the [User Manual](https://www.waveshare.com/w/upload/4/4d/RS485-to-eth-b-user-manual-EN-v1.33.pdf).

# Connections

Connect the device to your inverter, follow the [[Modbus Wiring Guide]] and make sure to follow the [[RS485 Wiring Guidelines]], if you are in doubt about what cable to use.

You can check if the device has successfully connected to your network by visiting one of:
- [http://192.168.1.200/](http://192.168.1.200/) or [http://192.168.1.201/](http://192.168.1.201/)
- If you have factory reset the device, the IP may be in the 251-254 range [http://192.168.1.254/](http://192.168.1.254/) 

If none of these work, (from Windows) please use VirCom (see below) to search for the device first, to get the corresponding IP.

The pinout of the device is clearly printed on the front label, you can't mess this up. 
- You connect two wires from the inverter **485B** and **485A** on the serial side. 
- Ethernet from your network (+ 2 power wires if not PoE) on the other side.

| Diagram | Installed (PoE version) |
| --- | --- |
|<img src="https://github.com/nathanmarlor/foxess_modbus/assets/4704172/357240fd-2f37-4b4c-b2ba-3867d7dd340f" width=50% height=50%>|<img src="https://github.com/nathanmarlor/foxess_modbus/assets/655860/984ee914-773d-4c93-972a-f6d66354ade9" width=50% height=50%>|



# Setup

You can set up your device from the web interface (by simply browsing to the IP_ADDRESS of the device) or use the dedicated tool (recommended).

I'll explain how to set it up using the tool.
To do so, download the file _VirCom_en.rar_ from [here](https://mega.nz/folder/Xd0TxbZA#ghhjmBHi8gJtsFgY4AkL8w) (make sure that the device is hooked up to you home network first), extract it and run the executable.


Windows Defender may ask you to allow VirCom on your network, click Allow access (you'll need to be Admin for this).

<p align="center">
  <img src="https://github.com/nathanmarlor/foxess_modbus/assets/4704172/485f7837-2bf9-4bfe-85f9-a8b57931a020" width=50% height=50%>
</p>

You'll be then presented with this interface -> Click on the "Device" tab.
<p align="center">
  <img src="https://user-images.githubusercontent.com/4704172/230362254-8221407c-390b-45cb-b0a2-3598fbda6f90.png" width=100% height=100%>
</p>

A new window will appear, and you'll see your new device listed - Double-click on this line.
<p align="center">
  <img src="https://user-images.githubusercontent.com/4704172/230362469-ea9a39bb-3b25-4192-8372-e7702635055d.png" width=100% height=100%>
</p>

And finally, you are presented with the "Device Settings" window.

OPTIONAL: Right out of the bat, you can consider upgrading the firmware to the latest available at the moment (V1.490 - June 2024). If you so desire, check the appendix at the end of this guide (search for the "Firmware Upgrade" appendix).

Now, copy the following settings:
<p align="center">
  <img src="https://user-images.githubusercontent.com/4704172/230365611-5fb44e45-eb85-4ee5-95cd-65766c7c1d80.png" width=100% height=100%>
</p>

Of course, ignore the IP_ADDRESS I used, you'll have your own.
Then click on "More Advanced Settings..." and enable the "Enable RS485 bus conflict detection, set 20ms (or something you're comfortable with).

OPTIONAL: You can also enable the Multi-Host setting, not required for a simple single-inverter installation.
<p align="center">
  <img src="https://user-images.githubusercontent.com/4704172/230366542-2ee78ea6-aa1b-4399-b6e6-665a1e3709f7.png" width=90% height=90%>
</p>

Hit the "OK" button (the Advanced Setting window will now close), and click on the "Modify Settings" button on the "Device Settings" window.
Then click on "Restart Dev" and wait for it to restart and become available again, connect to it and verify that all settings have been accepted.

OPTIONAL: Click the "Save As Default" button to make these settings the default ones, this should help you to reconfigure the device in case it loses its settings (by clicking "Load Default").

[NOTE: It's unclear to me where these settings are stored, so more test is needed to understand this feature completely.]

## Firmware Upgrade:

From the "Device Settings" window, click on the Firmware/Config button (at the bottom).
NOTE: You will find these same instructions on pages 48-52 of the user manual you can find online (or [here](https://mega.nz/folder/Xd0TxbZA#ghhjmBHi8gJtsFgY4AkL8w))

You will first need to upgrade the "Code file" (aka BIN file). Select the "Code file download mode" radio button, this will enable the related subsection, select the bin file using the "..." button on the right (you can download it from [here](https://mega.nz/folder/Xd0TxbZA#ghhjmBHi8gJtsFgY4AkL8w)) and press Download button at the bottom.
<p align="center">
  <img src="https://user-images.githubusercontent.com/4704172/230363083-95d0d300-5cbd-4854-84f7-23e0f3b8ef51.png" width=80% height=80%>
</p>

Then wait about 30 seconds for the device to finish the flashing (the LED stops blinking).
Now select the "Webpage directly download mode" radio button and select the folder containing the files (make sure you actually select the folder containing the files, you can get these by finding the "[configuration interface web file](https://files.waveshare.com/wiki/RS485-TO-ETH-B/Firmware/2043_waveshare_web_zx.zip)" section of the [waveshare wiki](https://www.waveshare.com/wiki/RS485_TO_ETH_B_burns_firmware))
<p align="center">
  <img src="https://user-images.githubusercontent.com/4704172/230364904-5fae82f5-7584-4bec-bce9-7d0cfac03e1c.png" width=80% height=80%>
</p>

Hit Download again.
Wait 30 seconds. Restart. Done. (you can verify the new FW has been flashed by going to the "Device Settings" window and checking under the "Device Info" section that the "Firmware version" matches the one you just flashed).


## Change device user & password ("Modify Key")

This is useful in case you want to protect your settings from being changed by someone else accessing the device on your network.

From the main page. click on the "Modify Key" button, insert the old key ("123456") and insert the new one (twice), hit OK.

<p align="center">
  <img src="https://github.com/nathanmarlor/foxess_modbus/assets/4704172/ed1e6215-e0bc-494e-806d-7779de2144a7" width=30% height=30%>
</p>

Now click on the "More Advanced Settings..." button and select the checkbox for the "Modify settings will need key" option, under the "Function Selection" section.

<p align="center">
  <img src="https://github.com/nathanmarlor/foxess_modbus/assets/4704172/da70235a-4919-4a07-83e1-fc2c81489a5a" width=90% height=90%>
</p>

Hit OK again, and now press the "Modify Settings" button on the main page to save and exit, you'll be now prompted to insert the new "Key" (aka passkey).
From now on you'll need to insert the "Key" whenever you make changes to your settings.

NOTE: The Key is also the password for the web interface login.

## Reset the device (Restore Factory Settings)

**Method 1** - After powering on, short the NC pin for 5 seconds:

<p align="center">
  <img src="https://github.com/nathanmarlor/foxess_modbus/assets/4704172/76e649a3-f4d8-4efb-b534-a220b07039e0" width=30% height=30%>
</p>

**Method 2** - Get the default parameters and modify the settings:

<p align="center">
  <img src="https://github.com/nathanmarlor/foxess_modbus/assets/4704172/0648e8dc-8355-437c-acae-d441f5a3ea17" width=90% height=90%>
</p>

# Troubleshooting

If you can connect to the Waveshare but it cannot communicate with the inverter (HA gives "No response received, expected at least 4 bytes (0 received)" and _modpoll_ gives "Reply time-out!"), you may need to factory reset the Waveshare, particularly if you have upgraded the firmware on it. See the instructions above.

### [WIP]
- Clear up confusion on how to Save/Load Default settings.

________________________________________________________
Guide created by Pietro Pasquero.
Thanks to Gianfranco Falco who helped me with this.
