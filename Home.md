### Creating a new datapack

Since version 2.0.0-beta, Diet uses datapacks for groups and effects. The following example will create a new group with the "gapple" name.

## 1. Creating the pack

inside `minecraft/saves/[world]/datapacks`:
```go
GappleDiet/
           data/
           |   dietplus/
           |            tags/
           |                 items/
           |                       gapple.json
           |   gapplediet/
           |              dietplus/
           |                       groups/
           |                       |      gapple.json
           |                       suites/
           |                       |      builtin.json
           pack.mcmeta
```

![Datapack structure](https://raw.githubusercontent.com/colduw/dietplus/main/.github/docs/datapack-structure.png)

<br>

The `GappleDiet/pack.mcmeta` is mandatory, put the following in it

```json
{
  "pack": {
    "description": "Example datapack for Minecraft 1.20.2 Diet",
    "pack_format": 18
  }
}
```
<br>

`data/dietplus/tags/items/gapple.json` houses all items that are going to be contributed to the "gapple" group when eaten, for example:
```json
{
    "values": [
        "minecraft:golden_apple",
        "minecraft:enchanted_golden_apple"
    ]
}
```
<br>

`data/gapplediet/dietplus/groups/gapple.json` defines the group's specifications, for example:
```json
{
  "display_name": "Gapples",
  "icon": "minecraft:enchanted_golden_apple",
  "color": "#ffff00",
  "order": 20,
  "default_value": 0.0,
  "gain_multiplier": 1.0,
  "decay_multiplier": 1.0,
  "beneficial": true
}
```
if `display_name` is empty, it will fallback to localization first, then the default group name

![New group example](https://raw.githubusercontent.com/colduw/dietplus/main/.github/docs/diet-new-group.png)

<br>

`data/gapplediet/dietplus/suites/builtin.json` defines how the group effects the player, for example:

```json
{
  "replace": false,
  "groups": [
    "gapple"
  ],
  "effects": [
    {
      "attributes": [
        {
          "name": "minecraft:generic.max_health",
          "operation": "add",
          "amount": 20.0
        }
      ],
      "conditions": [
        {
          "groups": ["gapple"],
          "match": "all",
          "above": 0.2,
          "below": 1.0
        }
      ]
    }
  ]
}
```

Will give +20 hearts to the player if the `gapple` group is above 20% (0.2), and below 100% (1.0). To match any group, use `every` instead of `all`

Other operations include: `multiply_base`, and `multiply_total`.

![New group effects example](https://raw.githubusercontent.com/colduw/dietplus/main/.github/docs/diet-custom-effect.png)


## 2. Applying the pack
Place the `GappleDiet` folder inside the world's `datapacks` folder, usually inside `minecraft/saves/[world]/datapacks`. (in multiplayer/on a dedicated server, it's usually just `[world]/datapacks`)

For more information about importing datapacks: https://minecraft.wiki/w/Tutorial:Importing_a_data_pack

After it's placed, you can check via `/datapack list`, and enable with `/datapack enable "file/GappleDiet"`.

> [!NOTE]
> using `/reload` should make the pack work then and there, but a full restart is recommended.

For more general information, read the minecraft wiki's entry on Datapacks: https://minecraft.wiki/w/Data_pack

<br>

## 3. Localizing the group name
Localization can be achieved by using resource packs. 
inside `minecraft/resourcepacks`:
```go
DietLocalization/
                 assets/
                 |      dietplus/
                 |               lang/
                 |                    en_us.json
                 pack.mcmeta
```

The json in the `lang` folder can be named from any of the supported languages. (https://minecraft.wiki/w/Language), and it should contain your group name. For example:

```json
{
    "groups.dietplus.gapple.name": "New Name!"
}
```

Enable it in the Resource Packs tab, for more information about Loading resource packs: https://minecraft.wiki/w/Tutorial:Loading_a_resource_pack

![Localization example](https://raw.githubusercontent.com/colduw/dietplus/main/.github/docs/diet-new-group-name.png)

<br>

> [!CAUTION]
> This tutorial was made for/in 1.20.2. In later versions, some features were changed in how datapacks need to be formatted.
> <hr>
> 
> In 1.20.6, operation names got changed.
> - `multiply_total` -> `add_multiplied_total`
> - `multiply_base`  -> `add_multiplied_base`
> - add is not affected, as if the operation doesn't match either of the aforementioned ones, it results to add.
> <hr>
> 
> In 1.21, the items folder was renamed
> - `tags/items` -> `tags/item`
> <hr>
> 
> In 1.21.2, the `generic.` prefix was dropped from attribute IDs.
> - `minecraft:generic.max_health` -> `minecraft:max_health`