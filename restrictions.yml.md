# General

restrictions.yml is where you setup what tools can mine what type of blocks. This is useful when utilizing the MMOCore custom tools that level up to the next type every 20 levels.

# Default Config

```
# Mining a block in creative will NOT drop any
# custom drops/will not apply block regen, etc.
#
# Any block specified in this config, wherever it
# is located, MUST be mined using the correct tool
# otherwise nothing will drop!

# The corresponding tool. It's CASE_SENSITIVE!
WOODEN_PICKAXE:

    # What the tool can mine.
    can-mine:
    - COAL_ORE

STONE_PICKAXE:
    can-mine:
    - IRON_ORE
    
    # The block break permissions the tool inherits.
    # e.g a stone pickaxe can mine iron ores PLUS
    # any block that the wooden pickaxe can mine.
    # Used to make the config much clearer.
    parent: WOODEN_PICKAXE

IRON_PICKAXE:
    parent: STONE_PICKAXE
    can-mine:
    - GOLD_ORE

GOLDEN_PICKAXE:
    parent: IRON_PICKAXE
    can-mine:
    - LAPIS_ORE

DIAMOND_PICKAXE:
    parent: GOLDEN_PICKAXE
    can-mine:
    - DIAMOND_ORE
    - EMERALD_ORE
    - REDSTONE_ORE
```

By default, the config is setup only for mining and has all of the pickaxes include. You **CAN** add axes, shovels, etc to this list and give them their own restrictions.

The options are very simple as well. You start by choosing the tool, then the can-mine, and then you list all of what it can mine under it. 

The parent option is used when your tools are tiering up, and you want the stronger tools to automatically inherit all of the blocks from the tools under it. This is just a nice organizational feature.
