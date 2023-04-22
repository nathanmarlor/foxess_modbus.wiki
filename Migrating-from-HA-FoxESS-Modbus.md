NOTE: When transferring away from the StealthChestnut HA-FoxESS-Modbus version, before installing this integration please remove the modbus: include from the configuration.yaml, it will look similar to this (depending on the path you chose)

```yaml
modbus: !include custom_components/foxmodbuslan/modbusUSB.yaml
```

AND if you have added the custom sensors (example listed below), remove them from your configuration.yaml as they are now provided from within the integration.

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

Save the configuration.yaml, Check Configuration is OK and Restart Home Assistant

Now install the FoxESS modbus integration via HACS