NOTE: When transferring away from the StealthChestnut HA-FoxESS-Modbus version, before installing this integration please remove the modbus: include from the configuration.yaml, it will look similar to this (depending on the path you chose)

```yaml
modbus: !include custom_components/foxmodbuslan/modbusUSB.yaml
```

AND if you have added the custom sensors Battery Discharge, Battery Charge, Grid Consumption (example listed below), remove them from your configuration.yaml as they are now provided from within the integration.

```yaml
  - name: "Battery Discharge"
    device_class: "power"
    unit_of_measurement: "kW"
    state: >
       {% if (states('sensor.battery_discharge_power') | float(default=0) ) > 0 %}
       {{ states('sensor.battery_discharge_power') | float(default=0) * 1 }}
       {% else %}
       0
       {% endif %}
```
Note: this integration adds **sensor.feed_in_energy_total** - this is the export energy reported since the inverter was installed and **sensor.feed_in_energy_today** which is the export energy reported for today. 
If you choose to allow this integration to update the energy dashboard automatically it will use these sensors, however if you choose to leave it using the old energy dashboard configuration using Utility meter (feedin_daily) or Riemann sum (feedin_sum) methods - you must change any reference in your configuration.yaml from the old format **sensor.feed_in_power** and replace it with the new **sensor.feed_in**

Changes to the energy dashboard will not effect your older energy statistics.

Save the configuration.yaml, Check Configuration is OK and Restart Home Assistant

Now install the FoxESS modbus integration via HACS