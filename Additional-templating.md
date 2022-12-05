## Find the five cheapest hours from now, and 07:00 tomorrow:

Try this template in /developer-tools/template. You can then extend and change the logic to create a binary sensor if we are currenty within those 5 hours, for example.

```
              {% set today=state_attr('sensor.priceanalyzer', 'raw_today') %}
              {% set tomorrow=state_attr('sensor.priceanalyzer', 'raw_tomorrow') %}
              {%-set nowTime = now().hour-%}
              {% set tonight = namespace(values=[], sorted = [], five_cheapest = [], is_in_cheapest_hours = false) %}
              {% for hour in today %}
                  {% if hour.start.hour >= nowTime and hour.start.hour >= 22 %}
                  {% set tonight.values = tonight.values + [{'start':hour.start,'end':hour.end,'value': hour.value}] %}
                  {% endif %}
              {%- endfor -%}
              {% for hour in tomorrow %}
                  {% if hour.start.hour <= 7 %}
                    {% set tonight.values = tonight.values + [{'start':hour.start,'end':hour.end,'value': hour.value}] %}
                  {% endif %}
              {%- endfor -%}
              {% set tonight.sorted = tonight.values |sort(attribute='value') %}

            {%for hour in tonight.sorted%}
                  {%if (tonight.five_cheapest | count)  < 5%}
                      {% set tonight.five_cheapest = tonight.five_cheapest + [{'start':hour.start,'end':hour.end,'value': hour.value}] %}
                  {% endif %}
              {%endfor%}

              Cheapest hours between now or 22:00 and before 07:00 tomorrow:
              The result is in tonight.five_cheapest:
              Time                          Pris
              {%for hour in tonight.five_cheapest%}
                  {{-hour.start}}     {{hour.value}}
              {%endfor%}

              
              is nowTime in those prices?  
              {%- for hour in tonight.five_cheapest %}
                {%-if now().hour == hour.start.hour %}
                {% set tonight.is_in_cheapest_hours = true %}
                {% endif %}
              {%- endfor %}

              {{tonight.is_in_cheapest_hours}}

              All the hours from now, until 7 in the morning, sorted by price, is present in tonight.values
              Time                          Pris
              {%for hour in tonight.values%}
                  {{-hour.start}}     {{hour.value}}
              {%endfor%}

              They can be sorted like this:
              {% set all_sorted = tonight.values |sort(attribute='value') %}
              Time                          Pris
              {%for hour in all_sorted%}
                  {{-hour.start}}     {{hour.value}}
              {%endfor%}
```


