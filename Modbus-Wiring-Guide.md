## Introduction

On the bottom of your FoxESS inverter is a large connector.

<img src="https://user-images.githubusercontent.com/568104/232339125-34d1e046-f667-40db-bbb7-6eccb04db99a.png" width="500px"/>

This has many smaller pins inside of it. Two of the pins are for the CT clamp, which should already be attached. Two of the remaining pins are for an RS485 connection, which lets you communicate directly with the inverter using Modbus. If you wire these pins to a Modbus to USB or Modbus to Ethernet adapter, this lets Home Assistant fetch data from your inverter, and even write some settings back to it.

This method of connection to your inverter is more powerful than [[Connecting a LAN cable|Direct Ethernet Connection to Inverter]]: there are some registers which are only available over RS485 (mainly around the BMS, and agent settings), and you can also write configuration settings back to the inverter, to change things like the Min/Max SoC, Work Mode, and charge periods. However, it's a little bit more fiddly and you'll have to spend a bit of money on an adapter.

## Preparation

On the front panel of the inverter, go to Settings -> Communication -> RS485 -> Device ID and check the slave ID for the inverter is set to 247 (in some cases, it seems to default to 000). The password is "0000" if required.

You'll need a Modbus to Ethernet/WiFi or Modbus to USB adapter, see the links in the sidebar to the right for some suggestions. You're welcome to use others, provided that they use the correct RS485 (not RS232) voltages.

You'll also need some cabling to connect your adapter to your inverter. Twisted pair works best for long runs, and many people use a length of CAT5 ethernet cable, taking one of a twisted pair for the A connection, and its partner for the B connection. Be aware however that CAT5 can be brittle and might snap around the grub screws. For short runs (a meter or two) even a length of cheap speaker cable will do.

You'll also want a screwdriver set.

## Power off your inverter

First, turn off your inverter:

NOTE: Turning off the inverter might cause some settings to get lost! On powering back on, if there are no error messages and status is 'Normal' but the inverter does not supply power, ensure the CT setting has not been lost ([video](https://www.youtube.com/watch?v=WoOPmAlFTuc)): Using the menus, Settings -> Feature -> Meter/CT - make sure it's set to CT and not Disable.

1. Your installer should have installed a big mains switch somewhere between your inverter and the fuse board, or perhaps on the fuse board itself, which should be clearly marked. Turn this off.
2. If your installer put a switch on the cables from your solar panels, turn this off. Otherwise, on the bottom left of your inverter is a switch to turn off the solar input: turn this until it clicks.
3. If you have batteries, turn off the BMS: press the power button then flip the circuit breakers off (to the left)
4. Wait for 10 seconds.

See the video by William Eccles here:

[![Video on disabling inverter power](http://img.youtube.com/vi/xBTtKaX-k14/0.jpg)](http://www.youtube.com/watch?v=xBTtKaX-k14)

## Disassemble Clamp

Disconnect the Meter/CT/RS485 connector shown in the image at the top of this page. There's a clip on each side which you can push in, and it should pop off. Make sure that you don't tug the CT clamp cable too hard, as it might come out.

Next, you need to disassemble it. Your installer may have left behind a small blue H-shaped tool: slip two of the arms into the two slots on the body of the connector, which will push down on two little clips and let it open up. If you don't have this tool you can use a pair of flathead screwdrivers.

<img src="https://github.com/nathanmarlor/foxess_modbus/assets/568104/acdd66a6-7448-4631-9473-3c6b43ccc920.jpg" width="300px"/>
<img src="https://github.com/nathanmarlor/foxess_modbus/assets/568104/225702e8-e192-4baf-9013-5a8eef8d47d4.jpg" width="300px"/>
<img src="https://github.com/nathanmarlor/foxess_modbus/assets/568104/599dcf26-2a1e-40a8-8886-d0bbf04b23d8.jpg" width="300px"/>

## Connect cable

This step depends on whether you've got a H1 or H3 inverter. **Check the manual which came with your inverter to be sure**, in case yours is different.

### H1 Inverter

<img src="https://user-images.githubusercontent.com/568104/232340265-b690e77f-720a-4157-a8d0-c282917b88bf.png" alt="H1 inverter manual screenshot" width="500px"/>

For the H1, you'll want to connect one wire to the "485A" connection (pin 4), and another to the "485B" connection (pin 3). Make sure you remember which is which, as you'll need to connect them the right way around to your adapter!

There are little grub screws on the sides of the pins.

### H3 Inverter

<img src="https://user-images.githubusercontent.com/568104/232340350-f4d8f183-8d63-45d5-9936-e4e1065d53c7.png" alt="H3 inverter manual screenshot" width="500px"/>

For the H3, you'll want to connect one wire to the "485A" connection (pin 1), and another to the "485B" connection (pin 2). These might also be called "Logger 485A" and "Logger 485B". **Do not** connect to "Meter 485A/B". Make sure you remember which is which, as you'll need to connect them the right way around to your adapter!

There are little grub screws on the sides of the pins.

### Adapter 

Connect the other ends of the wires to your adapter. Make sure you get them the right way around, see the pages linked in the sidebar for more info.

## Reassemble

Reassemble the clamp, and connect it back to your inverter, then power the inverter on:

1. Flip the fuses on the BMS to the right, then press the power button
2. Turn on the DC side of the inverter, doing the opposite of what you did to turn it off
3. Turn on the AC side of the inverter