# General

professions.yml is an extremely important, packed file with tons of options and things to change about all of the professions.

Under the default configuration I will break down all of the options and what they mean.

# Default Config

```
# MMOItems dropped when fishing.
# You need to indicate the region ID.
# Item Format: <ITEM_TYPE>.<ITEM_ID>
# 'tugs' corresponds to the amount of tugs needed to fish.
fishing-drops:
    test:
        normal-fish:
            coef: 3
            tugs: 4-5
            item: MATERIAL.FRESH_COD
            exp: 1-6

# Main (no profession) experience given to the player
# whenever he levels up one of his professions.
level-up-exp:
    FARMING:
        base: 10
        per-level: 2
    MINING:
        base: 20
        per-level: 3
    WOODCUTTING:
        base: 13
        per-level: 2.5
    SMITHING:
        base: 20
        per-level: 3
    FISHING:
        base: 20
        per-level: 3
    ALCHEMY:
        base: 20
        per-level: 3

# Display names given to tools when they level up!
tool-names:
    MINING:
    - '&bApprentice Pickaxe'
    - '&bNovice Pickaxe'
    - '&bIntermediate Pickaxe'
    - '&bMaster Pickaxe'
    - '&bInterstellar Pickaxe'
    WOODCUTTING:
    - '&bApprentice Axe'
    - '&bNovice Axe'
    - '&bIntermediate Axe'
    - '&bMaster Axe'
    - '&bInterstellar Axe'
    FARMING:
    - '&bApprentice Hoe'
    - '&bNovice Hoe'
    - '&bIntermediate Hoe'
    - '&bMaster Hoe'
    - '&bInterstellar Hoe'
    FISHING:
    - '&bApprentice Fishing Rod'
    - '&bNovice Fishing Rod'
    - '&bIntermediate Fishing Rod'
    - '&bMaster Fishing Rod'
    - '&bInterstellar Fishing Rod'

# Tool durabilities, change every 20 levels.
tool-durabilities:
    MINING:
    - '60'
    - '132'
    - '251'
    - '627'
    - '1562'
    WOODCUTTING:
    - '60'
    - '132'
    - '251'
    - '627'
    - '1562'
    FARMING:
    - '60'
    - '132'
    - '251'
    - '627'
    - '1562'
    FISHING:
    - '144'
    - '180'
    - '225'
    - '281'
    - '352'

# You can obtain tool enchanting gems by
# creating an MMOItem with ID 'TOOL_ENCHANT_GEM'.
```

# Breaking it all down

This config file may also seem very overwhelming, but it is not bad at all once you understand what you are looking at.

* fishing-drops

This is the first option you come across in professions.yml, and it is very, very important. Let's take a look at our example.

```
fishing-drops:
    test:
        normal-fish:
            coef: 3
            tugs: 4-5
            item: MATERIAL.FRESH_COD
            exp: 1-6
```

You never change the text "fishing-drops", that is just the title of the section.

The text under that, currently "test" is defining a worldguard region. You can setup different worldguard regions in different parts of your world that have different fishing drops! 

Next, tabbed into the "test" worldguard region is our first custom fishing drop called "normal-fish". 

Our normal fish has a coefficient of 3, takes between 4-5 tugs to pull out of the water, and will give you an MMOItem Material called "FRESH_COD". It will give you between 1-6 FISHING Experience, to level up your fishing profession and fishing rod, if you are using an MMOCore fishing rod.

* **tool-names**

Since MMOCore introduces new custom tools, you can choose how the name changes as they level up. By default, they change name and level up every 20 levels. The names provided go from level 20 to level 100. Anything after level 100 will not change name, but it will still level up. 

* **tool-durabilities**

Just like with how the names change every 20 levels, the tool changes to the next tier and changes durability as well. At level 20 the MMOCore wooden pickaxes becomes stone, and gets a new durability. By default Wood has 60, stone has 132, iron has 251, gold has 627, then diamond has 1562.

**Finally, in order to gain tool enchanting gems you simply create an MMOItem with ID TOOL_ENCHANT_GEM.** These custom enchants are still buggy.