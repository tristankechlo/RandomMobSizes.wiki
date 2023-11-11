With the config you can configure which mobs can spawn in which sizes.  
When a mob is not in the config it will spawn with the default size.  
After you changed the config you need to reload the config with the command `/random_mob_sizes config reload` or restart the game.

## Location
The config can be found here `./minecraft/config/random_mob_sizes.json`  
You can edit the config with any text editor. One with syntax highlighting/checking for json is recommended.  
You can check if the config has a valid json-syntax with [this website](https://jsonlint.com).

## Structure
### default_scaling
**Datatype**: ScalingType => see [[Scaling Types|Scaling-Types-2.0]] for more information.  
This scaling will be applied that are listed inside the whitelist, unless they are also listed in the blacklist.  
If an entity has an entry in `scaling_overrides`, that scaling will be used instead of this default scaling.

### include_list
**Datatype**: JsonArray => array/list of strings where each entry is a registered minecraft entity  
All entities listed in here will have the scaling from `default_scaling` applied, unless they are blacklisted or additionally defined in `scaling_overrides`.  
Supports wildcards to add all entities from another mod. Example `minecraft:*`  

### exclude_list
**Datatype**: JsonArray => array/list of strings where each entry is a registered minecraft entity  
All entities listed in here will not have the `default_scaling` applied, they still can have an entry in `scaling_overrides`.  
Supports wildcards to add all entities from another mod. Example `minecraft:*`  

### keep_scaling_on_conversion
**Datatype**: Boolean => either true or false  
Whether or not mobs should keeps its scaling when it they convert from one mob to another.  
This happens for example when a zombie villager is cured to a normal villager.

### scaling_overrides
**Datatype**: Key-Value-Map => entity string as key and a [[Scaling Type|Scaling-Types-2.0]] as value  
All entries in here will bypass the white/blacklist of the `default_scaling`.


## Default Config
the default config will look like this
```json
{
    "default_scaling": {
        "type": "static",
        "scaling": 1.0,
        "scale_health": "none",
        "scale_damage": "none",
        "scale_speed": "none"
    },
    "include_list": [
        "minecraft:*"
    ],
    "exclude_list": [
        "minecraft:shulker",
        "minecraft:wither"
    ],
    "keep_scaling_on_conversion": true,
    "scaling_overrides": {
        "minecraft:cow": {
            "type": "gaussian",
            "min_scaling": 0.5,
            "max_scaling": 1.5,
            "close_to_original": false,
            "scale_health": "normal",
            "scale_damage": "normal",
            "scale_speed": "inverse"
        },
        "minecraft:pig": {
            "type": "gaussian",
            "min_scaling": 0.5,
            "max_scaling": 1.5,
            "close_to_original": false,
            "scale_health": "normal",
            "scale_damage": "normal",
            "scale_speed": "inverse"
        },
        "minecraft:chicken": {
            "type": "uniform",
            "min_scaling": 0.5,
            "max_scaling": 1.5,
            "scale_health": "square",
            "scale_damage": "none",
            "scale_speed": "inverse_square"
        },
        "minecraft:frog": {
            "type": "gaussian",
            "min_scaling": 0.5,
            "max_scaling": 1.5,
            "close_to_original": false,
            "scale_health": "normal",
            "scale_damage": "normal",
            "scale_speed": "inverse"
        },
        "minecraft:sheep": {
            "type": "gaussian",
            "min_scaling": 0.5,
            "max_scaling": 1.5,
            "close_to_original": false,
            "scale_health": "normal",
            "scale_damage": "normal",
            "scale_speed": "inverse"
        },
        "minecraft:zombie": {
            "type": "difficulty",
            "peaceful": {
                "type": "static",
                "scaling": 1.3,
                "scale_health": "normal",
                "scale_damage": "normal",
                "scale_speed": "inverse"
            },
            "easy": {
                "type": "static",
                "scaling": 1.15,
                "scale_health": "normal",
                "scale_damage": "normal",
                "scale_speed": "inverse"
            },
            "normal": {
                "type": "static",
                "scaling": 1.0,
                "scale_health": "normal",
                "scale_damage": "normal",
                "scale_speed": "inverse"
            },
            "hard": {
                "type": "static",
                "scaling": 0.75,
                "scale_health": "normal",
                "scale_damage": "normal",
                "scale_speed": "inverse"
            }
        }
    }
}
```