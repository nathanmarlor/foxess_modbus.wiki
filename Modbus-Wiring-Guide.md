## Introduction

On the bottom of your FoxESS H1 inverter is a large connector.

<img src="https://user-images.githubusercontent.com/568104/232339125-34d1e046-f667-40db-bbb7-6eccb04db99a.png" width="500px"/>
<br><br>


Other model inverters have a different connector layout, so check your manual. You are looking for the connector marked Meter/CT/RS485. Newer inverters may use a 16-pin square connector instead of the 8-pin round one.

The connector has many smaller pins inside of it. Two of the pins are for the Meter or CT clamp, which should already be attached. Two of the remaining pins are for an RS485 connection, which lets you communicate directly with the inverter using Modbus. If you wire these pins to a Modbus to USB or Modbus to Ethernet adapter, this lets Home Assistant fetch data from your inverter, and even write some settings back to it.

This method of connection to your inverter is more powerful than [[Connecting a LAN cable|Direct Ethernet Connection to Inverter]]: there are some registers which are only available over RS485 (mainly around the BMS, and agent settings), and you can also write configuration settings back to the inverter, to change things like the Min/Max SoC, Work Mode, and charge periods. However, it's a little bit more fiddly and you'll have to spend a bit of money on an adapter.

## Preparation

On the front panel of the inverter, go to Settings -> Communication -> RS485 -> Device ID and check the slave ID for the inverter is set to 247 (H3, for example, defaults to 000). The default password is "0000".

You'll need a Modbus to Ethernet/WiFi or Modbus to USB adapter, see the links in the sidebar to the right for some suggestions. You're welcome to use others, provided that they use the correct RS485 (not RS232) voltages.

You'll also need some cabling to connect your adapter to your inverter. Twisted pair works best for long runs, and many people use a length of CAT5 ethernet cable, taking one of a twisted pair for the A connection, and its partner for the B connection. Be aware however that CAT5 can be brittle and might snap around the grub screws. For short runs (a meter or two) even a length of cheap speaker cable will do.

You'll also want a screwdriver set.

## Power off your inverter

First, turn off your inverter:

NOTE: Turning off the inverter might cause some settings to get lost! On powering back on, if there are no error messages and status is 'Normal' but the inverter does not supply power, ensure the Meter/CT setting has not been lost ([video](https://www.youtube.com/watch?v=WoOPmAlFTuc)): Using the menus, Settings -> Feature -> Meter/CT - make sure it's set to CT if you have a CT clamp, or Meter if you have a CHINT meter and is not set to Disable.

1. If your installer put a switch on the cables from your solar panels, turn this off. Otherwise, on the bottom left of your inverter is a switch to turn off the solar input: turn this until it clicks.
2. If you have batteries, turn off the BMS: press the power button then flip the circuit breakers off (to the left)
3. Turn off the AC / grid isolator, which should be clearly marked and located between your inverter and your main consumer board.
4. Wait for 10 seconds and check the inverter has powered down and the front panel screen is dark.

See the video by William Eccles here:

[![Video on disabling inverter power](http://img.youtube.com/vi/xBTtKaX-k14/0.jpg)](http://www.youtube.com/watch?v=xBTtKaX-k14)

## Disassemble Connector

Disconnect the Meter/CT/RS485 connector (shown in the image at the top of this page). There's a clip on each side which you can push in, and it should pop off. Make sure that you don't pull on the existing Meter/CT cable as you might break the existing wires.

Next, you need to disassemble the connector.

### H1 Inverter

Your installer may have left behind a small blue H-shaped tool: slip two of the arms into the two slots on the body of the connector, which will push down on two little clips and let it open up. If you don't have this tool, you can use a pair of flathead screwdrivers, or if you are fortunate enough to have access to a 3D printer can print yourself your very own H-shaped tool using [this](https://www.thingiverse.com/thing:6371390) model. 

<img src="/nathanmarlor/foxess_modbus/wiki/assets/ct-connector-1.jpeg" width="300px"/>
<img src="/nathanmarlor/foxess_modbus/wiki/assets/ct-connector-2.jpeg" width="300px"/>
<img src="/nathanmarlor/foxess_modbus/wiki/assets/ct-connector-3.jpeg" width="300px"/>

### H1-G2 Inverter with 16 pin connector

When fully disassembled, the connector looks like this:

<img src="https://github.com/user-attachments/assets/8c856e29-0799-4fa9-8b5e-2bbb715aff8b" width="500px"/>

Start by unscrewing the shell (the leftmost part in the above image) and pushing it down the cable.

Then, looking inside the connector from its end, note that there is a small clip (highlighted in pink, below):

<img src="https://github.com/user-attachments/assets/52ebee29-ad5f-40d7-ac3b-27307f010292" width="500px"/>

Taking a small flat-head screwdriver, gently push the clip upwards to unlock the connector. Then, using some pliers, gently pull on that clip to remove the internals of the connector from the outer casing.

To reassemble, reverse these steps. Note, if you cannot push the clip back into the locked position or insert the connector back into the inverter, you will have pushed the internals back into the outer casing in the wrong orientation. Remove the internals again, rotate the outer casing 180 degrees, then re-insert.

## Connect cable

This step depends on whether you've got a H1 or H3 inverter with an 8-pin or 16-pin connector. **Check the manual which came with your inverter to be sure**, in case yours is different.

### H1 Inverter

<img src="https://user-images.githubusercontent.com/568104/232340265-b690e77f-720a-4157-a8d0-c282917b88bf.png" alt="H1 inverter manual screenshot" width="500px"/>

For the H1, you'll want to connect one wire to the "485A" connection (pin 4), and another to the "485B" connection (pin 3). Make sure you remember which is which, as you'll need to connect them the right way around to your adapter!

There are little grub screws on the sides of the pins.

### H1-G2 Inverter with 16 pin connector

If you have a 16-pin connector instead of the 8-pin connector, the pin-out is different but the connections remain the same: "RS485A" is pin 4 and "RS485B" is pin 3.

![Screenshot 2024-07-19 102108](https://github.com/user-attachments/assets/1fa149a2-c05e-4961-813f-961065480975)

Your installer may have left you with some pins into which you insert your wires. These pins are approximately 2cm in length and have red ends. Insert your wires into the red ends of the pins and the pins into the connector.

### H3 Inverter

<img src="https://user-images.githubusercontent.com/568104/232340350-f4d8f183-8d63-45d5-9936-e4e1065d53c7.png" alt="H3 inverter manual screenshot" width="500px"/>

For the H3, you'll want to connect one wire to the "485A" connection (pin 1), and another to the "485B" connection (pin 2). These might also be called "Logger 485A" and "Logger 485B". **Do not** connect to "Meter 485A/B". Make sure you remember which is which, as you'll need to connect them the right way around to your adapter!

Tip for users connecting the Elfin EW11 to an H3: You can use Pin 8 for DC (+) connection, and Pin 5 for DC (-) connection to the Elfin - so there's no need for a separate power source.

### H3-Pro Inverter

<img width="835" alt="Screenshot 2024-10-18 at 08 09 21" src="https://github.com/user-attachments/assets/c3d27472-0c70-4cf8-8dfc-96a524acd308">

For the H3-Pro you'll want to connect one wire to the "EMS 485A" connection (pin 17), and another to the "EMS 485B" connection (pin 18). **Do not** connect to "Meter 485A/B". Make sure you remember which is which, as you'll need to connect them the right way around to your adapter!

### KH series Inverter

![KH inverter pinout](https://github.com/user-attachments/assets/e9a87eaf-f8dc-42da-b8e5-1d7db3046f14)

The KH series uses the same connector as the H3, but with a different pinout. If you get the meter and RS485 pairs mixed up, you'll get the RS485 RX light flashing constantly on the Modbus adaptor.

### Adapter 

There are little grub screws on the sides of the pins.

Example wiring for H1 below. Please note the poor wiring from the original installer (pin 8) for the CT clamp - if any of your pin connections need adjusting, now is the time to do it.

![ct-connector-h1](https://github.com/nathanmarlor/foxess_modbus/assets/34275825/f67b63c3-7bce-4e97-8966-2a7a296e0dd9)

Connect the other ends of the wires to your adapter. Make sure you get them the right way around, see the pages linked in the sidebar for more info.

## Reassemble

Reassemble the clamp, and connect it back to your inverter, then power the inverter on:

1. Turn the AC / grid isolator back on
2. Flip the DC breaker on the BMS to the right, then press the BMS power button
3. Turn on the DC side of the inverter, doing the opposite of what you did to turn it off

The inverter will power up. Check for any faults, check the Meter/CT and RS485 slave ID settings (described above) and Start the inverter. It will run through a 60 second check sequence and then go into normal operating mode. Check the grid and load power shown in the app to confirm the Meter or CT clamp are operating as expected.
