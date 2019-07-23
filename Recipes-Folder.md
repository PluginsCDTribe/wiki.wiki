# Overview

The recipes folder is split into a few different files. Brewing.yml, Furnace,yml, and smithing.yml. This is where you setup custom brewing, smelting, and setup the repair values for the custom rpg tools.

# Brewing.yml

```
# Every brewing recipe requires an empty water bottle.
# Make sure every brewing recipe has a different ID.
# It is only used as reference in the plugin, doesn't really matter.

# Brewing recipe ID
mana-pot-recipe:

    # Ingredient used to brew the empty water bottles.
    ingredient: MATERIAL.MANA_FLOWER
        
    # Items replacing empty water bottles when brewing is complete.
    result: CONSUMABLE.MANA_POTION
        
    # Time required to brew empty water bottles.
    cook-time: 10
```

Creating a custom recipe is super simple. First you give it an ID, which doesn't matter for in game because it is not displayed anywhere.

The "ingredient:" is the first thing you put in, and this is an MMOItem that is used for brewing. In this case, it as an MMOItems material that has the ID of MANA_FLOWER. When you put this into empty water bottles, it will begin brewing.

The "result" is the item that is the output of your brewing. In this example, when the brewing is complete it will give MMOItem's consumables named MANA_POTION.

The "cook-time" is how long it takes to brew.

You can setup tiered potions simply by creating new recipes that use the last recipe, as the new input, making a stronger potion.

# Furnace.yml

```
# Make sure every furnace recipe has a different ID.
# It is only used as reference in the plugin, doesn't really matter.

# Furnace recipe ID
emerald-recipe:

    # Item being smelted.
    ingredient: MATERIAL.EMERALD_GEODE
        
    # Item given as output.
    result: MATERIAL.SHINY_EMERALD
        
    # Time required to smelt the item.
    cook-time: 10
```

This is where you setup custom smelting recipes.

First you give it an ID, in this case emerald-recipe.

Then you pick the ingredient, which is the item that gets smelted.

Then you pick the result, which is the output. 

Both the ingredient and the result are MMOItems. In this case the input is an emerald geode and the output is a shiny emerald.

Cook-time defines how long the smelt takes.

**Note: May be a bit buggy at first, and items may not stack in the furnace**

# Smithing.yml

```
# The profession/tool type corresponding to the tool you want to repair.
FISHING:

    # The ID of the mmoitem used to repair the tool.
    REPAIR_FISHING:
     
        # The amount of uses repaired on the tool when
        # using the mmoitem in an anvil with a tool.
        amount: 10
            
        # The EXP given to the SMITHING profession
        # when using this mmoitem in an anvil.
        exp: 3
    
    REPAIR_FISHING2:
        amount: 20
        exp: 5
    
WOODEN:
    REPAIR_WOODEN:
        amount: 10
        exp: 3
    REPAIR_WOODEN2:
        amount: 20
        exp: 6
            
STONE:
    REPAIR_STONE:
        amount: 10
        exp: 4
            
IRON:
    REPAIR_IRON:
        amount: 20
        exp: 5
           
GOLDEN:
    REPAIR_GOLDEN:
        amount: 20
        exp: 5
            
DIAMOND:
    REPAIR_DIAMOND:
        amount: 30
        exp: 7
```

This is where you setup the repair amounts for MMOitems that repair custom MMOCore tools from the /rpg admin tool command.

FISHING: is for a fishing rod. The amount is the amount of repair it gives, and the EXP is the amount of smithing exp given when used in an anvil.

WOODEN: is for a wooden tool. Pickaxe, axe, hoe, etc. Same options as fishing.

**MANY PEOPLE WILL NOT USE THIS SMITHING PART AS IT REQUIRES TO USE THE CUSTOM ANVIL, AND CUSTOM TOOLS**