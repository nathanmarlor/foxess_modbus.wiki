_Note: This page is linked to from the integration. Do not remove or rename!_

We support different sets of features for different inverters, depending on how you are connected to your inverter.

In some cases, these are due to restrictions on the inverter itself: the H1 exposes far fewer registers over a direct LAN connection than it does over RS485, for instance. In other cases, this may be because we haven't identified the correct registers yet.

| Feature | H1/AC1/AIO Direct LAN | H1/AC1/AIO RS485 | H3/AIO | KH/KA |
|--|:--:|:--:|:--:|:--:|
| Read basic values | :heavy_check_mark: |:heavy_check_mark: |:heavy_check_mark: | :heavy_check_mark: |
| Read BMS values | :x: | :heavy_check_mark: | :x: | :heavy_check_mark: |
| Read energy totals | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Read fault codes | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Read/write charge periods | :x: | :heavy_check_mark: | :x: | :x: |
| Read/write work mode, min/max SoC | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:*1 |

*1 - KH series inverters on Manager firmware 1.16+ currently do not support input registers. FoxESS R&D aware and will be hopefully addressed in the next version. A temporary [patch](https://github.com/nathanmarlor/foxess_modbus/pull/512/commits/dab912da35e05078c3fb286ebdd55d94a490edbc) is in place to provide basic data access.

