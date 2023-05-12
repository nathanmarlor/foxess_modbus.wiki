This page is a work in progress, just beginning - I will add more visual and helper instructions shortly, however if you copy the yaml code below into a blank  automation (Settings, Automation & Scenes) it will perform as described.

This integration exposes some inverter controls (Work Mode, Change MinSoc, MaxSoc) that can be modified automatically in Home Assistant to meet certain conditions.

### Example - Setting Inverter Work Mode to Feed-in First between certain times of day

For this example a user would like their inverter to automatically change to 'Feed-In First' mode at (say) 9am each day which would let them maximise their export potential on products like Octopus Flux, returning to 'Self Use' at (say) 5pm.

The automation checks first that the work mode isn't already selected to minimise unnecessary writes to the inverter.

The YAML code would look like this

```
alias: Work Mode Change
description: "This automation changes the inverter work mode to feed in first at 9am and back to self use at 5pm"
trigger:
  - platform: time
    at: "09:00:00"
  - platform: time
    at: "17:00:00"
condition: []
action:
  - if:
      - condition: time
        after: "00:00:00"
        before: "16:59:59"
    then:
      - if:
          - condition: state
            entity_id: select.work_mode
            state: Self Use
        then:
          - service: select.select_option
            data:
              option: Feed-in First
            target:
              entity_id: select.work_mode
    else:
      - if:
          - condition: state
            entity_id: select.work_mode
            state: Feed-in First
        then:
          - service: select.select_option
            data:
              option: Self Use
            target:
              entity_id: select.work_mode
mode: single
```