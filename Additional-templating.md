## Find the five cheapest hours from now, and 07:00 tomorrow:

Try this template in /developer-tools/template. You can then extend and change the logic to create a binary sensor if we are currenty within those 5 hours, for example.

```
              {% set today=state_attr('sensor.priceanalyzer', 'raw_today') %}
              {% set tomorrow=state_attr('sensor.priceanalyzer', 'raw_tomorrow') %}
              {%-set now = now().hour | float(default=0)-%}
              {% set tonight = namespace(values=[], sorted = [], five_cheapest = [], ) %}
              {% for hour in today %}
                  {% if hour.start.hour >= now %}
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
          
              The result is in tonight.five_cheapest:
              Time                          Pris
              {%for hour in tonight.five_cheapest%}
                  {{-hour.start}}     {{hour.value}}
              {%endfor%}


              All the hours from now, until 7 in the morning, sorted by price, is present in tonight.values
              Time                          Pris
              {%for hour in tonight.values%}
                  {{-hour.start}}     {{hour.value}}
              {%endfor%}
```