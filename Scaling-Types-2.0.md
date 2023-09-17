### Attribute Scaling
all scaling types accept the scaling for the mob attribute health, damage and movement_speed  
the corresponding keys are `scale_health`, `scale_damage` and `scale_speed`

### Attribute Scaling Values
following values are possible for the previous attribute scaling types
- none => no scaling for the corresponding attribute
- normal => same scaling as the mob size
- square => scaling is squared `(scaling ✱ scaling)`
- inverse => scaling is inversed, attribute value gets lower when the mob gets larger and vice versa `(1 / scaling)`
- inverse_square => scaling is squared and inversed `(1 / (scaling ✱ scaling))`

## Static Scaling
the mob will always scaled by the amount specified  
can be easily setup in the config like this `"minecraft:bat": 1.25`, this will be parsed and converted to  
```json
"minecraft:bat": {
    "type": "static",
    "scaling": 1.25,
    "scale_health": "normal",
    "scale_damage": "normal",
    "scale_speed": "normal"
}
```
this would cause all newly spawned bats to be 25% larger than normal, their attributes (health, damage and speed) would be scaled alongside

## Uniform Scaling

## Gaussian Scaling