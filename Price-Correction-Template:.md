This will be available in an upcoming version.



Night lowering example:
```yaml

{%set hour = now().hour%} {%set night_lowering = 0%} {%if (hour > 22 or hour < 5) and current_hour.is_falling%} {%set night_lowering = -5%} {%endif%} 
```