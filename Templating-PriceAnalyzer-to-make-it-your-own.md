With templates in Home Assistant, you can make PriceAnalyzer behave differently.
Don't want it to boost at all?
Want it to boost extra, and save more when the price is really high, or really low?
Do you want it to boost more when the outside temperature is low?
Make a Template sensor, and customize PriceAnalyzer for your own needs. You can make a sensor for each room as well, if you want.

Firstly, if you use the supplied Blueprint, you have to remove this line(14), to be able to add sensors that PriceAnalyzer did not create as the 'PriceAnalyzer sensor':
```
integration: priceanalyzer
```


## Examples:


### Advanced example:
This template sensor will:
- Boost 1 degree if outside temp is over 5 degrees
- Boost 2 degrees if outside temp is under 5 degrees and the price is over or about to go over 2.
- Save 3 if the price is over or about to go over 1
- Save 4 if the price is over or about to go over 2
- Save 2 degrees if max-price for the day (and not one of the above).

This is used by myself right now, in Trondheim, with prices mainly under 1 NOK. So if the price suddenly peaks really high, PriceAnalyzer almost cuts all power for a few hours. If it's a bit cold outside, i'll boost enough beforehand to keep the house warm enough during the peaks. 
This might not suit your needs, but is an example of whats possible.
```
template:
  - sensor:
      - name: "PriceAnalyzer Custom"
        unit_of_measurement: "C"
        state: >-
            {%set analyzer = states.sensor.priceanalyzer%}
            {%set current_hour = analyzer.attributes.current_hour%}
            {%set temp = analyzer.state | float %}
            {%set outside_temp = states.sensor.ute_temperature.state | float(default=10)%}
            {%if temp > 0 and outside_temp > 5%}
              {%if current_hour.price_next_hour > 2.00 or current_hour.value > 2.00%} {{temp * 2}} 
              {%else%} {{temp}}
              {%endif%}
            {%else%}
              {%if current_hour.price_next_hour > 2.00 or current_hour.value > 2.00%} {{temp * 4}} 
              {%elif current_hour.price_next_hour > 1.00 or current_hour.value > 1.00%} {{temp * 3}} 
              {%elif current_hour.is_max%} {{temp * 2}}
              {%else%} {{temp}}
              {%endif%}
            {%endif%}
```


### Dont boost at all:
```
template:
  - sensor:
      - name: "PriceAnalyzer Custom"
        unit_of_measurement: "C"
        state: >-
          {%set analyzer = states.sensor.priceanalyzer%}
          {%set current_hour = analyzer.attributes.current_hour%}
          {%set temp = analyzer.state | float %}
          {{min(temp,0)}}
```