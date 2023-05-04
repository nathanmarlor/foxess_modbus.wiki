### Why do PV1 Power Total / Grid Consumption Total / Feed-in Total / etc show "Unknown"?

(And yet other sensors are showing correct data).

These are Riemann sum integral sensors provided by Home Assistant: they sum up the total energy seen on the corresponding "PV1 Power" sensor (etc) over time.

For some reason, Home Assistant needs to see a number of power values before it starts displaying a sum. Just leave it for a few hours and it should sort itself out. If your "PV1 Power" etc is showing 0 (e.g. because the sun is down), you may need to leave it until you get some non-zero values.

### How do I change my inverter settings?

(For example, change the IP address of the inverter, or change from a direct LAN connection to an RS485 adapter).

In Home Assistant, go to Settings -> Devices and Services. Some settings can be changed by clicking "CONFIGURE". Otherwise, remove and re-add the integration by clicking the 3 dots in the lower right, then Delete, and re-add using "ADD INTEGRATION" in the bottom right. As long as you keep the friendly name for your inverter(s) the same, your sensors and their history (and any customisations you've made) won't be lost.