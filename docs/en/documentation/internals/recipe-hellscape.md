# RECIPE HELLSCAPE

!!! abstract "Author: Idra"
    (Note: Justin wrote most of the vanilla recipe handling logic)

!!! abstract "Author: Vaan1310"
    (Note: I wrote most of the recipe auto-completion code, so you know who to insult in your sleep)

!!! danger
    !!! danger
        !!! danger
            !!! danger
                !!! danger
                    Welcome, mortal being, to the realm of madness. Here be dragons. Leave your light at the door, for otherwise you may uncover things in the shadows you never wished to see

---

## The problems

### RecipeChoice primer

In Rebar, we need to add new recipes to vanilla things, like the crafting table, furnace, etc. Easy right? Bukkit has a nice API which allows us to register new recipes with the server. When we register recipes, we need to provide a [RecipeChoice]. This is a sealed interface. The only available implementations are [ExactChoice], [MaterialChoice], and [ItemTypeChoice] (which is basically just MaterialChoice). 

- ExactChoice matches an item exactly. If anything at all is different (name, tool durability, even pdc contents, etc), it will fail to match.
- MaterialChoice and ItemTypeChoice match a material or a set of materials. They do not care about anything else like tool durability left, name, etc.

### Problem 1: Rebar items in vanilla recipes

Rebar uses items' [PersistentDataContainer] to keep track of the Rebar item type. This means that, guess what, MaterialChoice and ItemTypeChoice will match Rebar items. For example, a tin ingot is backed by an iron ingot. So, if you place a tin ingot in a crafting grid, the iron nugget recipe will match (because it uses a material choice) and you will be able to happily convert your tin ingot into iron nuggets. This is less than ideal.

### Problem 2: Bukkit recipe choices and fuzzy matching

Obviously, MaterialChoice and ItemTypeChoice are instantly off the table for any recipes involving Rebar items without some kind of extra recipe handling logic. So we can only really use ExactChoice. This is very limiting. For example, what if we want to allow using a bronze pickaxe with any amount of durability in a recipe?

We could try to use a MaterialChoice and then add a listener which corrects the output whenever someone attempts to register a recipe. But continuing with the bronze pickaxe example, the bronze pickaxe's backing item is a gold pickaxe. So if we want to allow using either a gold pickaxe or a bronze pickaxe, well, we have a problem. And there are other edge cases not mentioned here.

By now, your brain might be exploding. This is expected.

### Problem 3: Rebar recipe API

We need some kind of nice API which allows addons to create recipes. How do we specify recipe inputs in this API? We could re-use Bukkit's RecipeChoice and force ExactChoice to always be used. But this causes the same problems as above.

So, we could create our own API for adding recipes and keep using RecipeChoice for crafting recipes. But now we have two different formats for specifying recipe inputs, and everything needs to be adjusted to potentially work with both. On top of that, our custom recipe input type would require separate config adapters from recipe choices, leading to inconsistencies in configs.

Clearly, we would ideally want to have one unified API for specifying vanilla and Rebar recipes.

### Problem 4: Recipe autocompletion HELLSCAPE

Rebar does not like the recipe book. This is because while we can, for example, listen to crafting events and hijack the logic to partially solve the above problems, the recipe book is mostly clientsided. So even if we for example fix the output of the crafting table to prevent rebar items from being used in vanilla recipes, this will not translate to the recipe book.

---

## The solutions

### SIMPLIFIED summary diagram

![Original whiteboard planning out the system](img/summary-diagram.png)

### Unified API

Rebar has one API for handling both vanilla and custom recipes. It's important to understand how tf this works to understand the rest of this page. There are several main components:

!!! info "FluidChoice"
    'At least X amount of A, B, or C fluids'

    Has an associated config adapter FluidChoiceConfigAdapter

!!! info "ItemChoice"
    'At least X amount of A, B, or C items'

    Each possible item is represented as an InternalItemChoice and can have an associated predicate. This allows for extra checks to be done e.g. check all components of a bronze pickaxe are the same except for the remaining durability. A builder `ItemChoice.Builder` allows easy(ish) construction of ItemChoices.

    Has an associated config adapter ItemChoiceConfigAdapter.

!!! info "FluidOrItemChoice"
    A sealed interface implemented by both FluidChoice and ItemChoice, allowing you to represent both using one object.

!!! info "RebarRecipe"
    Represents one recipe of a given RecipeType.

!!! info "RecipeType"
    Represents one type of recipe, such as pipe bending recipes, table saw recipes, etc.

    Contains a list of all of the corresponding RebarRecipes.

!!! info "ConfigurableRecipeType"
    RecipeType, except with a loadRecipe method which attempts to load recipes from a config section. Recipes are loaded from the corresponding file using loadRecipe on startup.

### Vanilla recipe representations

We need some way to store the vanilla recipes. To do this, Rebar has its own representations of vanilla recipe types. These can be found in the `recipe.vanilla` package.

### Recipe result hijacking

Bukkit provides events for whenever a recipe is attempted or prepared. We listen to all of these events, and if there are any Rebar items present in the recipe inputs, we apply our own matching logic (detailed shortly) and manually override the result to either be null, or the correct output.

In practice, this is more complicated because of a large number of edge cases and other behaviours that must be accounted for, such as two bronze pickaxes being merged.

The logic for this is contained almost entirely within RecipeListener.

### Manual vanilla recipe matching

As mentioned above, if there is a Rebar item in a vanilla recipe, we need to invoke our own matching logic. This is because the vanilla matching logic cannot (as discussed previously) flexibly match Rebar items due to the limitations of RecipeChoice. To do this, we have a big file RecipeMatchingService containing utility methods to match every type of vanilla recipe that we process.

### Dummy recipes

There is a problem with recipe result hijacking which has been conveniently left out of the previous discussion. Consider a recipe for a machine added by a Rebar addon which has no corresponding similar vanilla recipe. If such a recipe is crafted in *some* contexts, such as in a furnace or a crafter

- ...we have neglected to register the recipe in favour of our own matching logic...
- ...and so no recipe matches the contents of the crafting grid...
- ...and so no event is fired.

!!! note 
    Dummy recipes are not required for every recipe type. For example, crafting tables fire an event whenever their input is updated which we can take advantage of.

To mitigate this, we register dummy recipes. These are recipes which use a MaterialChoice of the corresponding Rebar item's backing material for all of their inputs. Now, when the recipe for a hydraulic pipe bender is placed into a crafting table...

- ...the dummy recipe will match...
- ...the event will fire...
- ...and we'll intercept the event...
- ...and we'll do our own matching to ensure that the items in the crafting grid actually match (one of) the corresponding 'real' recipes

This can be thought of as registering a recipe with weaker constraints (i.e. it might match stuff that's not in the recipe) and then enforcing a stronger constraint (ensuring the recipe exactly matches) when we intercept the event.

### Representative recipes and client gaslighting

An additional problem is that the recipe book cannot really handle dummy recipes because they match way more than only the exact recipe. The dummy recipes cause lots of false positives, but with the recipe book, we prefer false negatives - this is less frustrating for the player. Therefore, we use packet magic to hide the recipes from clients. As far as the client is concerned, the dummy recipes do not exist.

But now there is a new problem: the recipe book does not actually contain any of the Rebar recipes. We do want the client to see *some* recipes. Therefore, we also register representative recipes. These recipes are effectively the opposite of dummy recipes; they have false negatives instead of false positives. This displays the recipes in the recipe book and *usually* is accurate, but in certain cases (i.e. fuzzy matching) is not.

### Recipe book completion hijacking

Remember how the recipe book is *mostly* clientsided? There is a PlayerRecipeBookClickEvent which is fired when the player attempts to complete a recipe using the recipe book. Since the client is provided with representative recipes instead of the actual recipes, there are scenarios where the recipe completion logic will think that a recipe cannot be completed when in actuality it can. To fix this, we listen to the PlayerRecipeBookClickEvent, check the recipe being completed, and force the recipe to be completed if it matches the real recipe.

??? note "Technical details"
    
    As of right now this is what is happening:
     - We intercept PlayerRecipeBookClickEvent
     - HandlerRecipeBookClick has to update the logic to fix the issue, made another class cuz it might get bigger, which it did
     - Many classes seem to use such behaviour, but we only care about crafting tables so we need to only process AbstractCraftingMenu, but by that point we did 99% of the logic anyway
     - handlePylonItemPlacement method should handle how placement takes place, we have a method but normallly it is handled by a method in AbstractCraftingMenu, so we need to use reflection to call some stuff around to simulate normal behaviour and just change what we need
     - PylonServerPlaceRecipe.placeRecipe, which is based on a delegate of ServerPlaceRecipe (the original one that was used in the original method), however most of ServerPlaceRecipe is closed, private methods, that can't be changed and aren't flexible so we need to make our own version (PylonServerPlaceRecipe).
     - we finally replace moveItemToGrid, which in turn require changes to other method until findSlotMatchingCraftingIngredient, so we can exclude from ItemOrExact.Item matches our pylon items, this is because minecraft matches items in 2 ways: ItemOrExact.Item (so material based matching), ItemOrExact.Exact (pdc and component, perfect matching).
     - stuff doesn't get moved to grid as expected, but it doesn't fail either, so we need to send a ghost recipe in said cases, this is handled by StackedItemContents#canCraft
     - StackedItemContents basically accounts for every item in the inventory in his own way, so I make a bunch of reflection in order to add a makeshift method accountPylonItems which makes pylon item stacks be process as ItemOrExact.Exact ALWAYS

     CONTINUATION AFTER <a href="https://github.com/PaperMC/Paper/pull/12017/">Predicate Choice PR</a>
     more war crimes to the series

     Paper decided to add stuff, and now the Ingredient class does another check to make sure
     to process ItemOrExact.Exact properly, there is also a stackPredicate for PredicateChoices
     now most recipes don't make use of these, especially vanilla recipes, and they are both set to null.

     The problem is that in these cases, exact choice is processed the exact same as a Material match, which stops us
     from patching properly the recipe auto-completion like before. So I created a special canCraft function
     that checks if there is no paper bull-shittery going on, if not, just fail to match any item that has ExactChoice
     because such use case is handled badly otherwise.

     This fixes the problem because we process rebar items in the inventory always as Exact choices,
     which get skipped in said case
     FAQ
     Q: There are edge cases?
     A: Normally Exact choices are processed properly, so the worst that can happen is some recipes trying to fail autocomplete,
     which is fine because we still fixed most of said occurrences.
     Q: Is this a paper bug?
     A: I don't know, normal registered recipes work as expected, we are literally altering the way StackContents processes
     items, I would not be surprised if that screws up something somewhere else that caused this bug, even if I doubt
     Q: Is there no better way to do this?
     A: Probably... I... don't really care anymore
---

## Appendix

### Original whiteboard planning out the system

![Original whiteboard planning out the system](img/recipe-whiteboard.png)



[PersistentDataContainer]: https://jd.papermc.io/paper/1.21.11/org/bukkit/persistence/PersistentDataContainer.html
[RecipeChoice]: https://jd.papermc.io/paper/26.1.2/org/bukkit/inventory/RecipeChoice.html
[ExactChoice]: https://jd.papermc.io/paper/26.1.2/org/bukkit/inventory/RecipeChoice.ExactChoice.html
[ItemTypeChoice]: https://jd.papermc.io/paper/26.1.2/org/bukkit/inventory/RecipeChoice.ItemTypeChoice.html
[MaterialChoice]: https://jd.papermc.io/paper/26.1.2/org/bukkit/inventory/RecipeChoice.MaterialChoice.html

