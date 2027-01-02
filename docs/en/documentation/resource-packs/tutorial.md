## Overview

To create a Rebar resource pack, you can use the Rebar resource pack generator. This documentation explains how to use it to create a resource pack for a Rebar addon.

The resource pack generator is a script which takes some inputs files and turns them into a texture pack. The input files are very similar to how a texture pack is structured, so if you have made a texture pack before this should be relatively easy.

??? question "Why is the Rebar resource pack generator needed? (Detailed explanation)"
    You may be used to creating resource packs by hand. However, this is harder to do with Rebar addons. Detailed explanation:

    Because Rebar supports **not** using resource packs, all of the systems have to be optional, which makes actually using the systems more complicated.
    
    Whenever you want to add a model to a Pylon item, you have to add an entry to the *vanilla* item model which backs that pylon item. As you add models for more and more items, the more large, complicated, and messy, the item models will get, and if an addon makes breaking changes, it becomes even trickier to update.

    This is especially true for custom block models, Rebar supports custom block textures by *using item models*, which means there is no actual block state system.

    In order to use rebar block states, you have to manually handle a LOT of custom model data, which exponentially increases the more properties a block has. Manually creating the item model definition entries for even a block such as a lever, becomes a **monumental** task for the normal person. This pack generator enables you to use the vanilla block state format and will automatically create ALL of the item models and item model definitions needed for the block.

    If you think you're up for the task of using block states for custom block models with Rebar without using a pack generator, [here](https://github.com/pylonmc/rebar-pack-generator-template/blob/master/assets/example_custom_lever.json)'s an example of what you need to create a lever with all of the vanilla block states.

## Prerequisites

Before using the Rebar pack generator, you need:

- a basic understanding of how to use and create [Minecraft Java Edition Resource Packs]
- a [GitHub] account
- a way to interact with [GitHub] on your computer, such as [GitHub Desktop]

## Setup

1. Go to [the rebar-pack-generator repository] and pressing the green "Use this template" button on the top right of the screen, then 'Create a new repository'
2. Choose a name. For example, the [pylon] resource pack repository is called [pylon-resource-pack]
3. Press 'Create repository'
4. [Clone] your newly created repository onto your computer
5. (Optional) Rewrite `README.md` with some information about your resource pack
6. Open `input/pack.mcmeta` and replace 'REPLACE_ME' with your addon name. ([Here](https://minecraft.wiki/w/Pack.mcmeta) is an explanation of `pack.mcmeta`)
7. Open `input/settings.json` and replace 'REPLACE_ME' with your addon name
8. Replace `input/pack.png` with an icon for your resource pack
9. Create a folder `input/assets`, then a folder `input/assets/<your addon name>`. This is where all the assets for your resource pack will go.

## Adding assets

Now that you are ready to create your resource pack, you need to add some assets to it. 

All assets go in the `input/assets/<your addon name>` folder. This folder is structured similarly to a normal resource pack.

Note: The generator will automatically handle adding any textures you supply it with to the blocks & items atlases respectively, you do not need to do it yourself as you would for a normal resource pack.

Click to see how to add assets for:

- [Items]
- [Blocks]
- [Armor]

## Generating the pack

Once you have added some assets, you will need to generate the resource pack.

1. Download [Python]
2. Use Python to run the `run.py` file
3. The resource pack will be in `output/<your pack name>.zip`

And you're done!

## Appendinx: Pack generator settings

The `input/settings.json` contains settings for the pack generator.

Available settings:

- `name`: The name of the generated file.
- `pack_squash`: Controls whether [Pack Squash] (a tool to minimise the size and load time of resource packs) is run on the generated pack.

[GitHub]: https://github.com/
[GitHub Desktop]: https://github.com/desktop

[the rebar-pack-generator repository]: https://github.com/pylonmc/rebar-pack-generator-template

[get started]: https://github.com/pylonmc/rebar-pack-generator-template/wiki/Getting-Started
[home page of this repo]: https://github.com/pylonmc/rebar-pack-generator-template

[pylon]: https://github.com/pylonmc/pylon
[pylon-resource-pack]: https://github.com/pylonmc/pylon-resource-pack

[Minecraft Java Edition Resource Packs]: https://minecraft.wiki/w/Resource_pack#Java_Edition
[Clone]: https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository

[Items]: items.md
[Blocks]: blocks.md
[Armor]: armor.md

[Pack Squash]: https://github.com/ComunidadAylas/PackSquash
[Python]: https://www.python.org/downloads/
