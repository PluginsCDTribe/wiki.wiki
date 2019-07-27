professions.yml is an extremely important, packed file with tons of options and things to change about all of the professions.

Under the default configuration I will break down all of the options and what they mean.

## Default Config

```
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

## Breaking it all down

* **tool-names**

Since MMOCore introduces new custom tools, you can choose how the name changes as they level up. By default, they change name and level up every 20 levels. The names provided go from level 20 to level 100. Anything after level 100 will not change name, but it will still level up. 

* **tool-durabilities**

Just like with how the names change every 20 levels, the tool changes to the next tier and changes durability as well. At level 20 the MMOCore wooden pickaxes becomes stone, and gets a new durability. By default Wood has 60, stone has 132, iron has 251, gold has 627, then diamond has 1562.

**Finally, in order to gain tool enchanting gems you simply create an MMOItem with ID TOOL_ENCHANT_GEM.** These custom enchants are still buggy.