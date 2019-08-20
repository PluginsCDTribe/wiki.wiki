MMOCore may be used to override default fishing drop tables.

## Fishing Experience
Using the `fishitem` [[experience source|Custom-Professions]], you can make players earn a certain amount of EXP when fishing specific items, like fishes, enchanted books, saddles, etc. The rarer the item, the more experience players should earn.

---

Currently, the `fishitem` experience source only supports item materials, which means a player will not get extra EXP from looting a mending enchanted book over a Power I enchanted book. The only way to bind specific experience amounts to amounts is to hook onto MMOItems items using the fishing drop tables which can be edited in the fishing.yml profession config file.

**If you don't want to utilize professions in general**, just ignore the fishing experience sources and use the fishing drop tables without specifying any experience. **If you don't want to utilize the MMOCore fishing drop tables**, just use the fishing experience sources, and delete any default fishing drop tables.

---

## Config example: /professions/fishing.yml
```
name: Fishing
experience:
    base: 20
    per-level: 3

exp-sources: {}

# Fishing drop tables which override MC default.
# When fishing, the plugin reads through all the drop tables
# and picks THE first one which all conditions are met!!
# You must put at first place the drop tables which
# have the most conditions/which are the most important.
# Number of tugs = number of times you need to click to fish.
on-fish:
    overriding-drop-table:
        conditions:
        - 'region{name=swamp,second-region}'
        
        # When drop table is read, one of these
        # items will be selected randomly.
        items:
        
        # Tugs needed: 4 to 5
        # Fishing EXP earned: 1 to 6
        - 'mmoitem{type=CONSUMABLE;id=SUSHI_ROLL;tugs=30-40;experience=1-6}'
        
        # Tugs needed: 10 to 20
        # Fishing EXP earned: 20 to 30
        - 'mmoitem{type=GEM_STONE;id=SPITEFUL_OPAQUE_DIAMOND;tugs=10-15;experience=20-30}'

    # Default drop table which always apply.
    # When removing every drop table, the vanilla
    # fishing mecanism is back.
    default:
        items:
        - 'vanilla{type=SALMON;tugs=4-5;experience=1-6}'
```

_As you can see, the default fishing config setup does not utilize fishing experience sources although you can add as many as you want._ Fishing drop tables are defined by two options: conditions and items.

When a player fishes, MMOCore goes through all the fishing drop tables and picks the first one which conditions are all met by the player. The only condition as of right now is the `region` condition which hooks onto WorldGuard. This condition lets you configure specific drop tables for each WorldGuard region. This lets you create specific regions where you can fish rarer items. You can use the [[waypoints]] system in parallel to create a unique fishing zone with rare drops!

If you create a drop table with no condition, make sure it's the last one otherwise it will always be chosen by MMOCore. Moreover creating a no-condition fishing drop table means that MMOCore fishing drop tables **always** override the default vanilla drop tables.

## Fishing drop table items
Fishing drop table items follow the same format as [[drop tables]] items **however** you must specify two extra parameters which are `tugs` i.e the amount of tugs you need in order to successfully fish the item, and `experience` which is the fishing experience given when successfully fishing the item. The experience may be a range.

### Tugs
MMOCore improves the default fishing mecanism by adding **tugs**. When a player catches a fish, the fish tries to resist, therefore the player must spam-click his fishing rod until it gives up! The tugs dictate the amount of clicks needed to catch the fish.
If a player stops clicking while the fish is resisting, the fish will eventually go away.