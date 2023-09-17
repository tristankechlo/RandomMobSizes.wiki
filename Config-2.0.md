WIP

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