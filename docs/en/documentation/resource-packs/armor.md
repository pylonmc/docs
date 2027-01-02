## Armor textures

Adding armor textures works exactly the same in vanilla.

!!! example
    **input/assets/<addon\>/equipment/bronze.json**

    ```json
    {
      "layers": {
        "humanoid": [
          {
            "texture": "pylon:bronze"
          }
        ],
        "humanoid_leggings": [
          {
            "texture": "pylon:bronze"
          }
        ]
      }
    }
    ```

    ---

    **input/assets/<addon\>/textures/entity/equipment/humanoid/bronze.png**

    ![](https://raw.githubusercontent.com/pylonmc/pylon-resource-pack/refs/heads/main/input/assets/pylon/textures/entity/equipment/humanoid/bronze.png)
    
    ---
    
    **input/assets/<addon\>pylon/textures/entity/equipment/humanoid_leggings/bronze.png**
    
    ![](https://raw.githubusercontent.com/pylonmc/pylon-resource-pack/refs/heads/main/input/assets/pylon/textures/entity/equipment/humanoid_leggings/bronze.png)

!!! info "Also see [the Minecraft Wiki page on equipment](https://minecraft.wiki/w/Equipment)"

## Armor trim item models

Armor trims applied to your custom armor will be rendered correctly when worn on a player. However, the item as it appears in your inventory requires some additional steps to display correctly.

!!! info "Custom overlay styles"
    For now, the resource pack generator just overlays the vanilla trim overlay textures, so if you are doing 3D icons or drastically different 2D shapes from vanilla, you may have to do it manually. However, if you are doing vanilla styled, it should work perfectly!

    Later down the line there will be ways to define your own overlays to allow more flexibility without having to manually do all of the work

Under the [Rebar Item Definition] for an armor item piece, simply add `"create_trims": "<piece>"` to the definition. `<piece>` should be be one of `helmet`, `chestplate`, `leggings`, or `boots`.

The generator will automatically create the item assets & model conditions for the armor trim.

!!! example
    **input/assets/<addon\>/items/armor/bronze_boots.json**
    ```json
    {
        "author": "Pandicka",
        "vanilla": "minecraft:copper_boots",
        "create_trims": "boots"
    }
    ```
    
    This would automatically create the models & model conditions for showing trims on bronze boots.


[Rebar Item Definition]: items.md
