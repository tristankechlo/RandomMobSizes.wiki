With the config you can configure which mobs can spawn in which sizes.  
When a mob is not in the config it will spawn with the default size.  
After you changed the config you need to reload the config with the command `/random_mob_sizes config reload` or restart the game.

## Location
The config can be found here `./minecraft/config/random_mob_sizes.json`  
You can edit the config with any text editor. One with syntax highlighting for json is recommended.  
You can check if the config has a valid json-syntax with [this website](https://jsonlint.com).

## Structure
### default_scaling
### whitelist
### blacklist
### keep_scaling_on_conversion
### scaling_overrides

## Scaling Types
#### Attribute Scaling
- none => no scaling for the corresponding attribute
- normal => same scaling as the mob size
- square => scaling is squared `(scaling ✱ scaling)`
- inverse => scaling is inversed, attribute value gets lower when the mob gets larger and vice versa `(1 / scaling)`
- inverse_square => scaling is squared and inversed `(1 / (scaling ✱ scaling))`
### Static Scaling
### Uniform Scaling
### Gaussian Scaling

## Default Config
the default config will look like this
```json
{
    "default_scaling": {
        "type": "gaussian",
        "min_scaling": 0.5,
        "max_scaling": 1.5,
        "scale_health": "normal",
        "scale_damage": "normal",
        "scale_speed": "normal"
    },
    "whitelist": [ "minecraft:*" ],
    "blacklist": [ "minecraft:shulker", "minecraft:wither" ],
    "keep_scaling_on_conversion": true,
    "scaling_overrides": {
        "minecraft:cow": {
            "type": "gaussian",
            "min_scaling": 0.5,
            "max_scaling": 1.5,
            "scale_health": "normal",
            "scale_damage": "normal",
            "scale_speed": "normal"
        },
        "minecraft:chicken": {
            "type": "uniform",
            "min_scaling": 0.5,
            "max_scaling": 1.5,
            "scale_health": "square",
            "scale_damage": "square",
            "scale_speed": "square"
        },
        "minecraft:pig": {
            "type": "gaussian",
            "min_scaling": 0.5,
            "max_scaling": 1.5,
            "scale_health": "normal",
            "scale_damage": "normal",
            "scale_speed": "normal"
        },
        "minecraft:sheep": {
            "type": "gaussian",
            "min_scaling": 0.5,
            "max_scaling": 1.5,
            "scale_health": "normal",
            "scale_damage": "normal",
            "scale_speed": "normal"
        }
    }
}
```