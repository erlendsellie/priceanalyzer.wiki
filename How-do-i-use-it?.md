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

I know, this Wiki was short. I'll expand it with some great tips.