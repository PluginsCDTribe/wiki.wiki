# Overview

Leveling is an important aspect to the classes and RPG setup. There are several ways to obtain EXP, and there are also several things you are able to level. 

By default, nothing gives EXP. You are able to set it up so that anything can give you EXP. To begin, there is your "main" level which affects your class level, and then there is a level for each profession. As you level up your professions, you can configure how much main EXP you obtain per level. This is all configurable in professions.yml:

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
    HERBALISM:
        base: 20
        per-level: 3
    LOCKPICK:
        base: 20
        per-level: 3
    ACROBATICS:
        base: 20
        per-level: 3
    SMELTING:
        base: 20
        per-level: 3

```

If you want to directly give main EXP to a player for finishing quests, doing tasks, or killing mobs, you can simply use the command! In order to get mobs to drop exp, you need to use MythicMobs and run commands on death that give MMOCore EXP.

You can toggle whether or not the main EXP level should [[override the vanilla EXP bar|EXP-Bar]].