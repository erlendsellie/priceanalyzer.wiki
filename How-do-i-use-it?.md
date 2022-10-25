## Blueprints
Using the blueprints, or create a new automation by yourself.
This can also be used in NodeRed, if that's your cup of tea.

Use this blueprint for the thermostat PriceAnalyzer Sensor:

[![Priceanalyzer blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Ferlendsellie%2Fpriceanalyzer%2Fblob%2Fmaster%2Fblueprints%2Fautomation%2Fpriceanalyzer%2Fpriceanalyzer.yaml)

Use this blueprint for the hot water heater sensor:
(Will not work for binary (on/off) use at the moment)

[![Hot water heater sensor blueprint.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Ferlendsellie%2Fpriceanalyzer%2Fblob%2Fmaster%2Fblueprints%2Fautomation%2Fpriceanalyzer%2Fpriceanalyzer_vvb.yaml)


Example Generic Thermostat for Hot Water Heater:

```
climate:
  - platform: generic_thermostat
    name: Varmtvannsbereder
    heater: switch.varmtvannsbereder
    target_sensor: sensor.vvb_calculated
    min_temp: 40
    max_temp: 80
    precision: 1
    hot_tolerance: 1
    cold_tolerance: 1
    min_cycle_duration:
      minutes: 10

```

## Using the Hot water heater sensor as a Binary sensor

The config can also be configured as binary on/off, if you don't have a temperature sensor on your water heater, like this: 

```
{
	"default_temp": "on",
	"five_most_expensive": "off",
	"is_falling": "off",
	"five_cheapest": "on",
	"ten_cheapest": "on",
	"low_price": "on",
	"not_cheap_not_expensive": "on",
	"min_price_for_day": "on"
}
```

To get this sensor as a binary sensor, you can utilize a template binary sensor, like this:

```
template:
  - binary_sensor:
      - name: "Binary VVB Sensor"
        state: >-
          {{states('sensor.vvbsensor')}}
```

You can then toggle a switch controlling the hot water tank like this:

```
  - id: toggleVVB
    alias: toggleVVB
    trigger:
      - platform: state
        entity_id: binary_sensor.binary_vvb_sensor
    action:
      - service: switch.turn_{{trigger.to_state.state}}
        entity_id: switch.hot_water_tank
```

Keep in mind that without temperature sensors on the heater, a cold shower can occur.
The blueprint will also not work for this setup, at the moment.