The following HA Automation may be useful for anyone on the Octopus Energy Flux tariff. During the Peak the import and export rates are high, so rather than charge the battery you are better off exporting any surplus. As a bonus, if you also add the Utility Meters you create to the Energy Dashboard you get more detail in your energy graphs:
![image](https://user-images.githubusercontent.com/46853524/232501025-4ad3030c-81c2-45a3-a0b1-be75b1899f1d.png)

Hopefully I've remembered everything!
First, read this / watch the youtube video for this article - it goes into how to set up helpers and utility meters. https://www.speaktothegeek.co.uk/2023/02/off-peak-tariffs-in-home-assistants-energy-dashboard/


You will need to set up 4x Time helpers:
* Flux Eco Start
* Flux Eco End
* Flux Peak Start
* Flux Peak End

and 6x Utility Meters:
* Electricity Export eco
* Electricity Export day
* Electricity Export peak
* Electricity Import eco
* Electricity Import day
* Electricity Import peak

Automation - copy and paste this into the new automation in step 3 from the article:
```
alias: "Energy: Octpus Flux Tariffs"
description: ""
trigger:
  - platform: time
    at: input_datetime.flux_eco_start
    variables:
      tariff: eco
      workmode: Self Use
  - platform: time
    at: input_datetime.flux_eco_end
    variables:
      tariff: day
      workmode: Self Use
  - platform: time
    at: input_datetime.flux_peak_start
    variables:
      tariff: peak
      workmode: Feed-in First
  - platform: time
    at: input_datetime.flux_peak_end
    variables:
      tariff: day
      workmode: Self Use
action:
  - service: select.select_option
    target:
      entity_id: select.electricity_import
    data:
      option: "{{ tariff }}"
  - service: select.select_option
    target:
      entity_id: select.electricity_export
    data:
      option: "{{ tariff }}"
  - service: select.select_option
    target:
      entity_id: select.work_mode
    data:
      option: "{{ workmode }}"
mode: single
```