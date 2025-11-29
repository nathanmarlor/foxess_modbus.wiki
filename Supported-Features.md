_Note: This page is linked to from the integration. Do not remove or rename!_

We support different sets of features for different inverters, depending on how you are connected to your inverter.

In some cases, these are due to restrictions on the inverter itself: the H1 exposes far fewer registers over a direct LAN connection than it does over RS485, for instance. In other cases, this may be because we haven't identified the correct registers yet.

| Feature | H1/AC1/AIO LAN | H1/AC1/AIO RS485 | H3/AC3/AIO | KH/KA | H1-WL | H3-Smart |
|--|:--:|:--:|:--:|:--:|:--:|:--:|
| Read basic values | :heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Read BMS values | :x: | :heavy_check_mark: | :heavy_check_mark:<sup>3</sup> | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Read energy totals | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Read fault codes | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Read/write work mode, min/max SoC | :x: | :heavy_check_mark: | :heavy_check_mark:<sup>3</sup> | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Read/write charge periods | :x: | :heavy_check_mark: | :x: | :x: | :x: | :x: |
| Force Charge / Discharge | :heavy_check_mark:<sup>1,2</sup> | :heavy_check_mark: | :heavy_check_mark:<sup>2,3</sup> | :heavy_check_mark:<sup>2</sup> | :heavy_check_mark: | :heavy_check_mark: |

<sup>1</sup> Force Charge / Discharge on the H1 LAN has the following restrictions:

 * Work Mode is not available, so this is exposed as a "Force Charge Mode" combobox.
 * Max SoC is not available. There is a separate "Force Charge Max SoC" sensor, and force charge will disable when the SoC reaches this value.
 * Min SoC *is* respected by the inverter, but cannot be set over modbus.
 * Since Work Mode is not available, when the Max Soc is reached, force charge will be disabled and the inverter will revert to its previous work mode (which may discharge the batteries).

<sup>2</sup> If you Force Charge during the day, the inverter will prioritise energy drawn from the grid over PV energy, which means your PV generation will probably drop to 0. This is the same as FoxESS's "Force Charge" template, but different to standard Charge Periods.

<sup>3</sup> Not supported by the AIO-H3 or Kuara H3.

