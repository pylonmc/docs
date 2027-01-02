## Prerequisites

It is recommended to understand [vanilla block state definitions] and to have read the section on [resource pack items] before proceeding.

## Understanding Rebar blocks

Just like Rebar items, Rebar blocks have an ID such as `pylon:hydraulic_press`. In Rebar items, this ID is given in the custom model data and is used to figure out which texture should be used for an item. For Rebar blocks, things are slightly more complicated.

There are two methods. For the majority of blocks, you only need to use the first one.

**Method 1: Air displays + custom model data**

All Rebar blocks use a vanilla block to represent themselves. For example, the mixing pot in Pylon is really a cauldron. This makes texturing them difficult, as if you were to change the texture of the cauldron, the texture normal cauldrons would also change. There isn't a nice way to determine what texture to render like there is with items.

Therefore, in Rebar, blocks have an item display tied to them which are slightly larger than the block. This means that by default, the displays are invisible to the player (because air has no texture). However, if you give the display a custom texture, it becomes visible to the player and so appears to give the block a texture.

The way you can texture these item displays is using the custom model data of their item. This custom model data contains the ID of the block (often along with other block state information).

**Method 2: Texturing display-only blocks**

Some Rebar blocks use invisible blocks (primarily structure voids) and represent themselves using only display entities. These display entities typically have custom model data which you can use to texture them.

Not all addons support this and it has to be added to the display entity. You may need to ask an addon developer to add support. (See Pylon for examples on how to do this).

!!! question "Why use the pack generator for this? (detailed explanation)"
    You may be wondering why you would even want to use this system, why not just do it yourself.
    
    There are 3 main reasons:
    1. Effort: If you are trying to support block states for rebar blocks, say a lever, it takes a gargantuan effort to do by hand.
    2. Maintainability: Even if you get past the initial hurdle of creating aaaaaalll of the model definition conditions you need, the moment you need to make any changes, it is another struggle.
    3. Organization: Because custom block models are done using the air item model, **all** rebar blocks using the system will be defined in a **single** json file. As you might imagine this file will get very massive, very fast.

    You may still be sceptical about how much effort this actually would take to do manually, so let's look at a real example. In [pylon], there is a block called the "manual core drill lever", which is just a lever block used in a multiblock structure. If you wanted to support giving it a custom model **and** support it's block states. Here is the entry you would have to add to the vanilla air [item model definition]:

    ??? example "Manual core drill lever"
        ```json
        {
          "when": "pylonbase:manual_core_drill_lever",
          "model": {
            "type": "minecraft:select",
            "property": "custom_model_data",
            "index": 1,
            "cases": [
              {
                "when": "facing=east",
                "model": {
                  "type": "minecraft:select",
                  "property": "custom_model_data",
                  "index": 2,
                  "cases": [
                    {
                      "when": "face=ceiling",
                      "model": {
                        "type": "minecraft:select",
                        "property": "custom_model_data",
                        "index": 3,
                        "cases": [
                          {
                            "when": "powered=false",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_x180_y270"
                            }
                          },
                          {
                            "when": "powered=true",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_x180_y270"
                            }
                          }
                        ]
                      }
                    },
                    {
                      "when": "face=floor",
                      "model": {
                        "type": "minecraft:select",
                        "property": "custom_model_data",
                        "index": 3,
                        "cases": [
                          {
                            "when": "powered=false",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_y90"
                            }
                          },
                          {
                            "when": "powered=true",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_y90"
                            }
                          }
                        ]
                      }
                    },
                    {
                      "when": "face=wall",
                      "model": {
                        "type": "minecraft:select",
                        "property": "custom_model_data",
                        "index": 3,
                        "cases": [
                          {
                            "when": "powered=false",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_x90_y90"
                            }
                          },
                          {
                            "when": "powered=true",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_x90_y90"
                            }
                          }
                        ]
                      }
                    }
                  ]
                }
              },
              {
                "when": "facing=north",
                "model": {
                  "type": "minecraft:select",
                  "property": "custom_model_data",
                  "index": 2,
                  "cases": [
                    {
                      "when": "face=ceiling",
                      "model": {
                        "type": "minecraft:select",
                        "property": "custom_model_data",
                        "index": 3,
                        "cases": [
                          {
                            "when": "powered=false",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_x180_y180"
                            }
                          },
                          {
                            "when": "powered=true",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_x180_y180"
                            }
                          }
                        ]
                      }
                    },
                    {
                      "when": "face=floor",
                      "model": {
                        "type": "minecraft:select",
                        "property": "custom_model_data",
                        "index": 3,
                        "cases": [
                          {
                            "when": "powered=false",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever"
                            }
                          },
                          {
                            "when": "powered=true",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on"
                            }
                          }
                        ]
                      }
                    },
                    {
                      "when": "face=wall",
                      "model": {
                        "type": "minecraft:select",
                        "property": "custom_model_data",
                        "index": 3,
                        "cases": [
                          {
                            "when": "powered=false",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_x90"
                            }
                          },
                          {
                            "when": "powered=true",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_x90"
                            }
                          }
                        ]
                      }
                    }
                  ]
                }
              },
              {
                "when": "facing=south",
                "model": {
                  "type": "minecraft:select",
                  "property": "custom_model_data",
                  "index": 2,
                  "cases": [
                    {
                      "when": "face=ceiling",
                      "model": {
                        "type": "minecraft:select",
                        "property": "custom_model_data",
                        "index": 3,
                        "cases": [
                          {
                            "when": "powered=false",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_x180"
                            }
                          },
                          {
                            "when": "powered=true",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_x180"
                            }
                          }
                        ]
                      }
                    },
                    {
                      "when": "face=floor",
                      "model": {
                        "type": "minecraft:select",
                        "property": "custom_model_data",
                        "index": 3,
                        "cases": [
                          {
                            "when": "powered=false",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_y180"
                            }
                          },
                          {
                            "when": "powered=true",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_y180"
                            }
                          }
                        ]
                      }
                    },
                    {
                      "when": "face=wall",
                      "model": {
                        "type": "minecraft:select",
                        "property": "custom_model_data",
                        "index": 3,
                        "cases": [
                          {
                            "when": "powered=false",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_x90_y180"
                            }
                          },
                          {
                            "when": "powered=true",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_x90_y180"
                            }
                          }
                        ]
                      }
                    }
                  ]
                }
              },
              {
                "when": "facing=west",
                "model": {
                  "type": "minecraft:select",
                  "property": "custom_model_data",
                  "index": 2,
                  "cases": [
                    {
                      "when": "face=ceiling",
                      "model": {
                        "type": "minecraft:select",
                        "property": "custom_model_data",
                        "index": 3,
                        "cases": [
                          {
                            "when": "powered=false",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_x180_y90"
                            }
                          },
                          {
                            "when": "powered=true",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_x180_y90"
                            }
                          }
                        ]
                      }
                    },
                    {
                      "when": "face=floor",
                      "model": {
                        "type": "minecraft:select",
                        "property": "custom_model_data",
                        "index": 3,
                        "cases": [
                          {
                            "when": "powered=false",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_y270"
                            }
                          },
                          {
                            "when": "powered=true",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_y270"
                            }
                          }
                        ]
                      }
                    },
                    {
                      "when": "face=wall",
                      "model": {
                        "type": "minecraft:select",
                        "property": "custom_model_data",
                        "index": 3,
                        "cases": [
                          {
                            "when": "powered=false",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_x90_y270"
                            }
                          },
                          {
                            "when": "powered=true",
                            "model": {
                              "type": "minecraft:model",
                              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_x90_y270"
                            }
                          }
                        ]
                      }
                    }
                  ]
                }
              }
            ]
          }
        }
        ```
    
    As you can see, it's massive. You may also notice there are a LOT of different models needed for the different rotations,
    you would have to create all of those model variants yourself.

    Now if you compare it to the rebar block state definition you would use instead

    ??? example "Rebar block state definition"
        ```json
        {
          "author": "Pandicka",
          "properties": ["facing", "face", "powered"],
          "variants": {
            "face=ceiling,facing=east,powered=false": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
              "x": 180,
              "y": 270
            },
            "face=ceiling,facing=east,powered=true": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
              "x": 180,
              "y": 270
            },
            "face=ceiling,facing=north,powered=false": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
              "x": 180,
              "y": 180
            },
            "face=ceiling,facing=north,powered=true": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
              "x": 180,
              "y": 180
            },
            "face=ceiling,facing=south,powered=false": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
              "x": 180
            },
            "face=ceiling,facing=south,powered=true": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
              "x": 180
            },
            "face=ceiling,facing=west,powered=false": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
              "x": 180,
              "y": 90
            },
            "face=ceiling,facing=west,powered=true": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
              "x": 180,
              "y": 90
            },
            "face=floor,facing=east,powered=false": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
              "y": 90
            },
            "face=floor,facing=east,powered=true": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
              "y": 90
            },
            "face=floor,facing=north,powered=false": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever"
            },
            "face=floor,facing=north,powered=true": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on"
            },
            "face=floor,facing=south,powered=false": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
              "y": 180
            },
            "face=floor,facing=south,powered=true": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
              "y": 180
            },
            "face=floor,facing=west,powered=false": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
              "y": 270
            },
            "face=floor,facing=west,powered=true": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
              "y": 270
            },
            "face=wall,facing=east,powered=false": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
              "x": 90,
              "y": 90
            },
            "face=wall,facing=east,powered=true": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
              "x": 90,
              "y": 90
            },
            "face=wall,facing=north,powered=false": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
              "x": 90
            },
            "face=wall,facing=north,powered=true": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
              "x": 90
            },
            "face=wall,facing=south,powered=false": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
              "x": 90,
              "y": 180
            },
            "face=wall,facing=south,powered=true": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
              "x": 90,
              "y": 180
            },
            "face=wall,facing=west,powered=false": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
              "x": 90,
              "y": 270
            },
            "face=wall,facing=west,powered=true": {
              "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
              "x": 90,
              "y": 270
            }
          }
        }
        ```

    You can tell the difference, the rebar block state definition will generate all of the many nested cases and possibilities, and will automatically create any variants needed for the model based on the rotations you supply in it.

## Block models/textures (Method 1)

Just like with items, to give Rebar blocks a custom model/texture, you will need to create a definition file and a model.

### 1. Definition file

Create a file `input/assets/<addon>/blocks/<block name>.json` and add the following: 

```json title="input/assets/<addon>/blocks/<block name>.json"
{
    "author": "AUTHORS_NAME",
}
```

`author` is an optional field for crediting the author and doesn't affect anything visually

!!! example
    ```json title="input/assets/pylon/blocks/bronze_block.json"
    {
        "author": "Pandicka",
    }
    ```

!!! note
    If for some reason you cannot name the file after the ID of the block, you can manually define the ID inside of the definition json under `"id": "<whatever-the-id-is>"`. You might need to do this if it contains characters unsupported in file names, or if there is a collision of IDs somehow.

### 2. Model

Next, you need to create a model for your block. There are several different types of model.

If you're unsure which one you need, check Generated Cube Model first.

- [Generated Cube Model](#generated-cube-model) ('one simple texture on all faces of the block') 
- [Simple Model](#simple-model) ('a custom model but without any custom logic')
- [Advanced Model](#advanced-model) ('MAXIMUM POWER')

Once you have added a model, you're done!

## Block models/textures (Method 2)

TODO

## Model types

### Generated Cube Model

Shows a cube with the same texture on each size.

1. Obtain your texture as a `.png` file.
2. Put the texture under `input/assets/<addon>/textures/block/<block name>.png`. **`<block name>` must be the same as the name of the definition file.**

That's it!

!!! tip
  It is recommended to keep your subfolders in sync. For example, if your definition is located at `input/assets/pylon/block/metals/bronze_block.json`, your texture should be at `input/assets/pylon/textures/blocks/metal/bronze_block.png`. This helps with finding corresponding textures and definitions easily. However, it is not mandatory.

### Simple Model

Shows a custom model but cannot handle any custom model data logic.

1. Create your [item model](https://minecraft.wiki/w/Model#Item_models) and textures for your block. [Blockbench](https://blockbench.net/) is a useful tool for this. **Take care to create an item model, not a block model (the reason is explained in the first section).**
2. You should end up with a `.json` file and `.png` texture(s).
3. Put your `.png` textures under `inputs/assets/<addon>/textures/block/`.
4. Put your `.json` file under `input/assets/<addon>/models/block/`. It is recommended to name it the same as your block definition file.
5. If your model has the same name as the block definition, you don't need to do anything further. Otherwise, add a default variant field to your definition file and then add a `model` field pointing at the model. (See example 2).

!!! example "Example 1 (same name)"
    **input/assets/pylon/block/mixing_pot.json**

    ```json
        {
            "author": "Pandicka",
            "vanilla": "minecraft:copper_horse_armor"
        }
    ```
    
    ---

    **input/assets/pylon/models/block/mixing_pot.json**
    
    ```json
        {
            ...
        }
    ```

!!! example "Example 2 (different names)"
    **input/assets/pylon/block/mixing_pot.json**

    ```json
        {
            "author": "Pandicka",
            "variants": {
                "": {
                    "model": "<addon>:block/<model_path>"
                }
            }
        }
    ```
    
    ---

    **input/assets/pylon/models/block/blablabla.json**
    
    ```json
        {
            ...
        }
    ```

### Advanced Model

Allows you to take advantage of more complicated Rebar blocks with block states.

!!! note Advanced block model format
    The format for advanced block models almost exactly follows [vanilla block state definitions]. There are two differences:

    1. Rebar block state definitions **do not** support `multipart` block state definitions. It only supports `variants` based definitions.
    2. Rebar block state definitions have an additional field, `properties`, which is used for validation.

!!! Finding Rebar block state properties
    To find Rebar block state properties:

    1. Place down a Rebar block
    2. Run `/rb debug` to get the debug stairs
    3. Right click the block with the debug stairs
    4. In chat, you will see (under item -> components -> custom model data -> strings) all the available block states

1. Find the Rebar block state properties for the block you're texturing.
2. Put your `.png` textures under `inputs/assets/<addon>/textures/block/`.
3. Put your `.json` model files under `input/assets/<addon>/models/block/`.
4. In your block definition file, create the `variants` in [the same way you do for vanilla resource packs](https://minecraft.wiki/w/Blockstates_definition#JSON_format).
5. In your block definition file, add `properties`. This should be a list of *all* block state properties the Rebar block has. It should be ordered the same way it is ordered when you use the debug stairs to obtain a block's custom model data.

!!! note "Creating `variants`"
    You may find it helpful to copy the block state definition for the vanilla block that the Rebar block uses. For example, the core drill lever is nearly 1:1 copied from the vanilla block state definition. You can find the vanilla definitions under `assets/minecraft/blockstates/<vanilla_block_id>.json`, if you know how to access vanilla Minecraft's assets.

!!! example
    **input/assets/pylon/blocks/magic_altar.json**

    ```json
    {
      "author": "Pandicka",
      "properties": ["type"],
      "variants": {
        "type=bottom": {
          "model": "pylon:block/machines/magic_altar"
        },
        "type=top": {
          "model": "pylon:block/machines/magic_altar_top"
        }
      }
    }
    ```

    **input/assets/pylon/models/machines/magic_altar.json**

    ```json
    {
        ...
    }
    ```

    **input/assets/pylon/models/machines/magic_altar_top.json**

    ```json
    {
        ...
    }
    ```

[pylon]: https://github.com/pylonmc/pylon
[getting started]: https://github.com/pylonmc/rebar-pack-generator-template/wiki/Getting-Started
[Adding Assets]: https://github.com/pylonmc/rebar-pack-generator-template/wiki/Adding-Assets
[adding custom item models]: https://github.com/pylonmc/rebar-pack-generator-template/wiki/Adding-Custom-Item-Models
[rebar item definitions]: https://github.com/pylonmc/rebar-pack-generator-template/wiki/Adding-Custom-Item-Models#rebar-item-definition
[Pack Generation]: https://github.com/pylonmc/rebar-pack-generator-template/wiki/Pack-Generation

[Generated Cube Model]: #Generated-cube-model
[Simple Block Model]: #Simple-block-model
[Advanced Block Model]: #Advanced-block-model

[vanilla block state definitions]: https://minecraft.wiki/w/Blockstates_definition
[item display]: https://minecraft.wiki/w/Display#Item_Displays
[item model definition]: https://minecraft.wiki/w/Items_model_definition
[item model]: https://minecraft.wiki/w/Model#Item_models
[custom model data]: https://minecraft.wiki/w/Data_component_format#custom_model_data
[advanced tooltips]: https://minecraft.wiki/w/Debug_hotkey#List_of_debug_hotkeys

[confetti popper]: https://github.com/pylonmc/pylon-resource-pack/tree/input/assets/pylon/items/tools/confetti_popper.json

[Blockbench]: https://www.blockbench.net/
