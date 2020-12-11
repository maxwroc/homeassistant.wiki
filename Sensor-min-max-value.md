The best way to track min/max value is via [statistics sensor](https://www.home-assistant.io/integrations/statistics). It provides a standard set of statistical values for given sensor (keep in mind that it has to be stored via [recorder](https://www.home-assistant.io/integrations/recorder/)).

```yaml
- platform: statistics
  name: Outside temp stats
  entity_id: sensor.thermometer_outside_temperature
  sampling_size: 1440
  max_age:
    days: 1
```

The `max_age` defines a lookup / time window for which the values should be calculated. 

It is good to adjust the `sampling_size` as the default value is 20. The best way to calculate this value is to take number of seconds in your time window (max_age) and divide by the frequency how often your sensor updates (to not miss any spikes - as long you are interested). For example the temperature at home or outside doesn't change very often so using 60s as an update interval is more than enough.

In 1 day we have 84600 seconds so sampling size calculation should be as follows

```
84600 / 60 = 1440
```

Pretty convenient way of displaying the results is to use [multi-entity-row](https://github.com/benct/lovelace-multiple-entity-row) card. This way you can put all of them in the single line in entities card:

![image](https://user-images.githubusercontent.com/8268674/101962271-a4a86580-3c03-11eb-8321-2dc7c2a14ce6.png)

```yaml
type: entities
entities:
  - type: custom:multiple-entity-row
    entity: sensor.outside_temp
    entities:
      - entity: sensor.outside_temp_stats
        attribute: min_value
        name: min
      - entity: sensor.outside_temp_stats
        attribute: max_value
        name: max
```