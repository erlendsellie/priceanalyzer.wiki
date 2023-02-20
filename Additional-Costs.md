Additional Costs
Add a template as additional costs, and PriceAnalyzer will also evaluate changes in grid price.


Example with Tensio 2023 Grid prices, and Norways Subsidy which will be in effect from cirka september 2023:
```yaml
 {%set hour = now().hour%}
 {%set month = now().month %}
 {%set extra = 0.01%}
 {% if month <= 3%}
  {%if hour > 21 or hour < 6%}
    {%set price = extra + 0.2145 %}
  {%else%}
    {%set price = extra + 0.3020 %}
  {% endif %}
{%else%}
   {%if hour > 21 or hour < 6%}
     {%set price = extra + 0.2980 %}
   {%else%}
     {%set price = extra + 0.3855 %}
   {% endif %} 
{% endif %} 

{%set threshold_for_subsidy = 0.875%}
{%set subsidy = max((current_price-threshold_for_subsidy)*0.9,0)%}

{{(price - subsidy) | round(4)}}
```


See ArveVM's full documentation here:
[https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/packages/integrations/priceanalyzer.md](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/packages/integrations/priceanalyzer.md)

```
{% set hour = now().hour %}
{% set month = now().month %}
{% set year = now().year %}

{% set hour_start_night = 22 %}
{% set hour_start_day   = 6 %}

{% set spot_markup      = 0.029%}
{% set enova_fee        = 0.0125 %}

{% if year == 2022 %}
    {% set state_fee        = 0.1926 %}
    {% set transport_night  = 0.1250 %}
    {% set transport_day    = 0.2000 %}
{% else %}
      {% set transport_night  = 0.1500 %}
      {% set transport_day    = 0.2250 %}
      {% if month <= 3  %}
        {% set state_fee      = 0.1145 %}
      {%else%}
        {% set state_fee      = 0.1980 %}
    {% endif %}
{% endif %}

{% set price =         spot_markup %}
{% set price = price + enova_fee %}
{% set price = price + state_fee %}

{% if hour >= hour_start_night or hour < hour_start_day %}
  {% set price = price + transport_night %}
{% else%}
  {% set price = price + transport_day %}
{% endif %}
{{ price | round(4)}}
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

Tensio example with Tibber extra cost for 2023:
```
{%set hour = now().hour%}
{%set month = now().month %}
{%set extra = 0.01%}
{% if month <= 3  %}
  {%if hour > 21 or hour < 6%}
    {%set price = extra + 0.2145 %}
  {%else%}
    {%set price = extra + 0.3020 %}
  {% endif %}
{%else%}
  {%if hour > 21 or hour < 6%}
    {%set price = extra + 0.2980 %}
  {%else%}
    {%set price = extra + 0.3855 %}
  {% endif %}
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