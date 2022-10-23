## PriceAnalyzer Temperature Correction

Shows when PriceAnalyzer intends to save, and when to boosts for today and tomorrow, with Nordpool-prices and additional costs.

![image](https://user-images.githubusercontent.com/18458417/197388506-d623cb01-141d-4e44-b384-5a3aa21975a0.png)

```
type: custom:apexcharts-card
update_interval: 5min
header:
  show_states: true
  title: PriceAnalyzer
  show: true
now:
  show: true
graph_span: 48h
span:
  start: day
experimental:
  hidden_by_default: true
apex_config:
  chart:
    height: 500
  stroke:
    width: 1
  yaxis:
    - show: true
      id: pris
      decimalsInFloat: 0
      floating: false
      forceNiceScale: true
      extend_to: end
      min: auto
      max: auto
    - decimalsInFloat: 0
      id: binary
      floating: true
      forceNiceScale: true
      extend_to: now
      show: false
      opposite: true
      max: 1000
      min: 0
series:
  - entity: sensor.priceanalyzer
    yaxis_id: pris
    extend_to: now
    name: Price
    unit: Øre/kWh
    curve: stepline
    color: tomato
    show:
      legend_value: false
      in_header: false
    data_generator: |
      let today =  entity.attributes.raw_today.map((entry) => {
        return [new Date(entry.start), (entry.value) * 100];
      });
      if(entity.attributes.tomorrow_valid) {
      let tomorrow = entity.attributes.raw_tomorrow.map((entry) => {
              return [new Date(entry.start), (entry.value) * 100];
            });
        return today.concat(tomorrow);
      }
      return today;
  - entity: sensor.priceanalyzer
    yaxis_id: binary
    name: Boost
    type: area
    curve: stepline
    color: '#00360e'
    opacity: 1
    show:
      in_header: false
      legend_value: false
    data_generator: |
      let today =  entity.attributes.raw_today.map((entry) => {
        return [new Date(entry.start), ((entry.temperature_correction > 0 ? 1 : 0) * 10000)];
      });
      if(entity.attributes.tomorrow_valid) {

        let tomorrow = entity.attributes.raw_tomorrow.map((entry) => {
          return [new Date(entry.start), ((entry.temperature_correction > 0 ? 1 : 0) * 10000)];
        });
        return today.concat(tomorrow);
      }
      return today;
  - entity: sensor.priceanalyzer
    yaxis_id: binary
    name: Save
    type: area
    curve: stepline
    color: '#4f0500'
    opacity: 1
    show:
      in_header: false
      legend_value: false
    data_generator: |
      let today =  entity.attributes.raw_today.map((entry) => {
        return [new Date(entry.start), ((entry.temperature_correction < 0 ? 1 : 0))];
      });
      if(entity.attributes.tomorrow_valid) {

        let tomorrow = entity.attributes.raw_tomorrow.map((entry) => {
          return [new Date(entry.start), ((entry.temperature_correction < 0 ? 1 : 0))];
        });
        return today.concat(tomorrow);
      }
      return today;
  - entity: sensor.priceanalyzer
    yaxis_id: binary
    name: 10 cheapest
    type: area
    curve: stepline
    color: '#00360e'
    opacity: 0.2
    show:
      hidden_by_default: true
      in_header: false
      legend_value: false
    data_generator: |
      let today =  entity.attributes.raw_today.map((entry) => {
        return [new Date(entry.start), ((entry.is_ten_cheapest ? 1 : 0))];
      });
      if(entity.attributes.tomorrow_valid) {

        let tomorrow = entity.attributes.raw_tomorrow.map((entry) => {
          return [new Date(entry.start), ((entry.is_ten_cheapest ? 1 : 0))];
        });
        return today.concat(tomorrow);
      }
      return today;
  - entity: sensor.priceanalyzer
    yaxis_id: binary
    name: 5 most expensive
    type: area
    curve: stepline
    color: '#4f0500'
    opacity: 0.2
    show:
      hidden_by_default: true
      in_header: false
      legend_value: false
    data_generator: |
      let today =  entity.attributes.raw_today.map((entry) => {
        return [new Date(entry.start), ((entry.is_five_most_expensive ? 1 : 0))];
      });
      if(entity.attributes.tomorrow_valid) {

        let tomorrow = entity.attributes.raw_tomorrow.map((entry) => {
          return [new Date(entry.start), ((entry.is_five_most_expensive ? 1 : 0))];
        });
        return today.concat(tomorrow);
      }
      return today;
  - entity: sensor.priceanalyzer
    yaxis_id: binary
    name: 5 cheapest
    type: area
    curve: stepline
    color: lime
    opacity: 0.2
    show:
      hidden_by_default: true
      in_header: false
      legend_value: false
    data_generator: |
      let today =  entity.attributes.raw_today.map((entry) => {
        return [new Date(entry.start), ((entry.is_five_cheapest ? 1 : 0))];
      });
      if(entity.attributes.tomorrow_valid) {

        let tomorrow = entity.attributes.raw_tomorrow.map((entry) => {
          return [new Date(entry.start), ((entry.is_five_cheapest ? 1 : 0))];
        });
        return today.concat(tomorrow);
      }
      return today;

```
## Hot Water Heater chart

Displays the calculated setpoint for the hot water heater, with the price from Nordpool, power usage from the hot water tank, and temperature in the hot water tank.
![image](https://user-images.githubusercontent.com/18458417/197388332-1de908bb-6f38-4fad-ad34-a73a0e967c30.png)


```
type: custom:apexcharts-card
update_interval: 10min
header:
  show_states: true
  title: PriceAnalyzer VVBTemp
  show: true
now:
  show: true
graph_span: 48h
span:
  start: day
experimental:
  hidden_by_default: true
apex_config:
  chart:
    height: 500
  stroke:
    width: 1
  yaxis:
    - show: true
      id: pris
      decimalsInFloat: 0
      floating: false
      forceNiceScale: true
      extend_to: end
      min: auto
      max: auto
    - decimalsInFloat: 0
      id: temp
      forceNiceScale: true
      extend_to: now
      show: true
      opposite: true
      min: 30
      max: 85
    - decimalsInFloat: 0
      id: temp
      forceNiceScale: true
      extend_to: now
      show: false
      opposite: true
      min: 30
      max: 85
    - seriesName: Power
      decimalsInFloat: 0
      opposite: true
      unit_of_measurement: W
      show: false
      max: 4000
      min: 0
series:
  - entity: sensor.priceanalyzer
    yaxis_id: pris
    extend_to: now
    name: Price
    unit: Øre/kWh
    curve: stepline
    color: tomato
    show:
      legend_value: false
      in_header: false
    data_generator: |
      let today =  entity.attributes.raw_today.map((entry) => {
        return [new Date(entry.start), (entry.value) * 100];
      });
      if(entity.attributes.tomorrow_valid) {
      let tomorrow = entity.attributes.raw_tomorrow.map((entry) => {
              return [new Date(entry.start), (entry.value) * 100];
            });
        return today.concat(tomorrow);
      }
      return today;
  - entity: sensor.vvbsensor
    yaxis_id: temp
    name: VVBTemp
    type: line
    curve: stepline
    color: lime
    extend_to: now
    show:
      in_header: false
      legend_value: false
    data_generator: |
      let today =  entity.attributes.raw_today.map((entry) => {
        return [new Date(entry.start), (entry.temp) ];
      });
      let tomorrowData = entity.attributes.raw_tomorrow.map((entry) => {
                return [new Date(entry.start), (entry.temp) ];
            });
      return today.concat(tomorrowData);
  - entity: sensor.vvb_calculated
    yaxis_id: temp
    name: Temperatur
    color: cyan
    extend_to: now
  - entity: sensor.priceanalyzer
    attribute: current_price
    transform: return x * 100
    unit: Øre/Nok
    name: Pris
    show:
      in_chart: false
      in_header: true
  - entity: sensor.vvbsensor
    name: VVBTemp
    show:
      in_chart: false
      in_header: true
    group_by:
      duration: 10min
      func: avg
  - entity: sensor.varmtvannsbereder_electric_consumption_w
    extend_to: now
    type: area
    name: VVB
    color: '#967600'
    opacity: 1
    unit: W
    group_by:
      duration: 20min
      func: avg
```