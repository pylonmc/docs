## Understanding Rebar Items

All Rebar items have a custom ID, similar to how all Minecraft items have an ID such as `minecraft:iron_ingot`. For example, the bronze ingot from pylon has an id of `pylon:bronze_ingot`. Rebar items will always have a [custom model data] string with their custom id. Resource packs can check the custom model data strings, and use it to change the model rendered. For example, the bronze ingot is normally a copper ingot, but the model can be changed to a custom bronze ingot model. Many Rebar GUI items also have a custom key - for example, `rebar:item/ui/background`.

To get the ID of a Rebar item, hold it in your hand and run `/rb key`.

More complicated items may have additional custom model data aside from the ID, but for now we will just focus on simple item models.

!!! note "Subdirectories"
    If you need to put a file under `input/assets/<addon>/<some_folder>`, you can *also* put the file under any subfolder.

    For example, if you need to create a file `bruh.json` under `input/assets/pylon/items`, the following locations are valid:
    
    - `input/assets/pylon/items/bruh.json`
    - `input/assets/pylon/items/ui/bruh.json`
    - `input/assets/pylon/items/ui/bruhs/bruh.json`
    - ...etc

## Item models/textures

To give Rebar items a custom model/texture, you will need to create a definition file and a model.

### 1. Definition file

Create a file `input/assets/<addon>/items/<item name>.json` and add the following: 

```json title="input/assets/<addon>/items/<item name>.json"
{
    "author": "AUTHORS_NAME",
    "vanilla": "minecraft:<item_id>"
}
```

`author` is an optional field for crediting the author and doesn't affect anything visually
`vanilla` is a required field and should be set to the vanilla item model (e.g. `minecraft:copper_ingot`) used by the Rebar item. You can find this out by checking what the item looks like without any resource pack. You can find out the ID of an item using [this website](https://minecraft-ids.grahamedgecombe.com/)

!!! example
    ```json title="input/assets/pylon/items/bronze_ingot.json"
    {
        "author": "Pandicka",
        "vanilla": "minecraft:copper_ingot"
    }
    ```

### 2. Model

Next, you need to create a model for your item. There are several different types of model.

If you're unsure which one you need, check Generated 2D Model first.

- [Generated 2D Model](#generated-2d-model) ('one simple texture') 
- [Simple Model](#simple-model) ('multiple textures but no special logic')
- [Block Item Model](#block-item-model) ('just use the block model as the item model too')
- [Advanced Model](#advanced-model) ('MAXIMUM POWER')

Once you have added a model, you're done!

## Model types

### Generated 2D Model

Uses a single texture.

1. Obtain your texture as a `.png` file.
2. Put the texture under `input/assets/<addon>/textures/item/<item name>.png`. **`<item name>` must be the same as the name of the definition file.**

That's it!

!!! tip
  It is recommended to keep your subfolders in sync. For example, if your definition is located at `input/assets/rebar/items/ui/background.json`, your texture should be at `input/assets/rebar/textures/item/ui/background.png`. This helps with finding corresponding textures and definitions easily. However, it is not mandatory.

### Simple Model

Supports items which require multiple textures without any custom model logic. For example, dyeable items or 3D items.

1. Create your [item model](https://minecraft.wiki/w/Model#Item_models) and textures for your item. [Blockbench](https://blockbench.net/) is a useful tool for this.
2. You should end up with a `.json` file and `.png` texture(s).
3. Put your `.png` textures under `inputs/assets/<addon>/textures/item/`.
4. Put your `.json` file under `input/assets/<addon>/models/item/`. It is recommended to name it the same as your item definition file.
5. If your model has the same name as the item definition, you don't need to do anything further. Otherwise, add a `model` field to your definition file pointing at the model. (See example 2).

!!! example "Example 1 (same name)"
    **input/assets/pylon/items/bronze_cannon.json**

    ```json
        {
            "author": "Pandicka",
            "vanilla": "minecraft:copper_horse_armor"
        }
    ```
    
    ---

    **input/assets/pylon/models/item/bronze_cannon.json**
    
    ```json
        {
            ...
        }
    ```

!!! example "Example 2 (different names)"
    **input/assets/pylon/items/bronze_cannon.json**

    ```json
        {
            "author": "Pandicka",
            "vanilla": "minecraft:copper_horse_armor",
            "model": "pylon:item/blablabla"
        }
    ```
    
    ---

    **input/assets/pylon/models/item/blablabla.json**
    
    ```json
        {
            ...
        }
    ```

### Block Item Model

Uses the corresponding block model for the item model.

To use this, you need to have a corresponding block definition. The block definition must have the same name as the item definition. It will be used automatically; no additional work is needed.

### Advanced Model

Allows you to take advantage of [item model definitions]. Used for more complex items, such as animated items (crossbow, spyglass, etc).

1. Create models, textures, and [item model definitions] you need for your item.
2. Put your `.png` textures under `inputs/assets/<addon>/textures/item/`.
3. Put your `.json` model files under `input/assets/<addon>/models/item/`.
4. Modify your item definition with a new `model` section and paste your item model definition in there:

```json title="input/assets/<addon>/items/<item name>.json"
{
    "author": "<author name>",
    "vanilla": "minecraft:<vanilla item model>",
    "model": {
        ...
    }
}
```

!!! example "See the [confetti popper] for an example"


[getting started]: https://github.com/pylonmc/rebar-pack-generator-template/wiki/Getting-Started
[Adding Assets]: https://github.com/pylonmc/rebar-pack-generator-template/wiki/Adding-Assets
[Custom Armor Textures]: https://github.com/pylonmc/rebar-pack-generator-template/wiki/Adding-Custom-Armor-Textures
[Pack Generation]: https://github.com/pylonmc/rebar-pack-generator-template/wiki/Pack-Generation

[Generated 2d Model]: #Generated-2d-model
[Simple Model]: #Simple-model
[Block Item Model]: #Block-item-model
[Advanced Model]: #Advanced-model

[item model definitions]: https://minecraft.wiki/w/Items_model_definition
[item model]: https://minecraft.wiki/w/Model#Item_models
[custom model data]: https://minecraft.wiki/w/Data_component_format#custom_model_data
[advanced tooltips]: https://minecraft.wiki/w/Debug_hotkey#List_of_debug_hotkeys

[confetti popper]: https://github.com/pylonmc/pylon-resource-pack/tree/main/input/assets/pylon/items/tools/confetti_popper.json

[Blockbench]: https://www.blockbench.net/
