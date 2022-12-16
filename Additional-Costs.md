Additional Costs
Add a template as additional costs, and PriceAnalyzer will also evaluate changes in grid price. This example is from MøreNett, where the Gridprice is cheaper at night:


```
{%set hour = now().hour%}
{%set extra = 0.01%}
{%set price = extra%}
{%if hour > 21 or hour < 6%}
  {%set price = price + 0.1375 %}
{%else%}
  {%set price = price + 0.2125 %}
{% endif %}
{{price | round(4)}}

```

Example for adding the difference between day and night for the grid price tariff for Tensio:

```
{%set hour = now().hour%}
{%if hour > 21 or hour < 6%}
  {{ 0.01 }}
{%else%}
  {{0.0787 + 0.01 }}
{% endif %}
```

Tensio full price:
```
{%set hour = now().hour%}
{%set extra = 0.01%}
{%set price = extra%}
{%if hour > 21 or hour < 6%}
  {%set price = price + 0.2839 %}
{%else%}
  {%set price = price + 0.3626 %}
{% endif %}
{{price | round(4)}}
```

Example for Agder Energi:
```
{%set hour = now().hour%}
{%set extra = 0.01%}
{%set price = extra%}
{%if hour > 21 or hour < 6%}
  {%set price = price + 0.4251 %}
{%else%}
  {%set price = price + 0.5251 %}
{% endif %}
{{price | round(4)}}
```


Example for Elvia:
```
{%set hour = now().hour%}
{%set isWeekend = now().isoweekday() > 5%}
{%set extra = 0.01%}
{%set price = extra%}
{%set hour = 6%}
{%if hour >= 22 or hour < 6 or isWeekend %}
  {%set price = price + 0.3685 %}
{%else%}
  {%set price = price + 0.4310 %}
{% endif %}
{{price | round(4)}}
```