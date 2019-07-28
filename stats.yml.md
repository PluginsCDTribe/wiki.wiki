# Overview

stats.yml is the file that handles things from default statistics, to levelup statistics, to custom enchant setup, to enchant format. This file will be used frequently as you balance and tweak your values. 

# Default Config

```
default:
    ATTACK_DAMAGE:
        base: 1
        per-level: 0
    ATTACK_SPEED:
        base: 4
        per-level: 0
    MAX_HEALTH:
        base: 20
        per-level: 0
    MOVEMENT_SPEED:
        base: .2
        per-level: 0
    ARMOR:
        base: 0
        per-level: 0
    ARMOR_TOUGHNESS:
        base: 0
        per-level: 0
    SPEED_MALUS_REDUCTION:
        base: 0
        per-level: 0
    KNOCKBACK_RESISTANCE:
        base: 0
        per-level: 0
    HEALTH_REGENERATION:
        base: .1
        per-level: 0
    MAX_MANA:
        base: 20
        per-level: 0
    MANA_REGENERATION:
        base: .166
        per-level: .03
    MAX_STELLIUM:
        base: 20
        per-level: 0
    STELLIUM_REGENERATION:
        base: .01
        per-level: 0
    
    # Reduces the amount of tugs needed to fish fishes.
    # (When set to 30, 30% of the tugs will be removed).
    FISHING_STRENGTH:
        base: 0
        per-level: 0.3
        min: 0
        max: 40
    
    # Chance of instantly fishing.
    CRITICAL_FISHING_CHANCE:
        base: 5
        per-level: 0
        min: 0
        max: 70
            
    # Chance of being dragged in the waters
    # by the fish when trying to catch it,
    # once the player has NOT successfully
    # fished (conditional probability).
    CRITICAL_FISHING_FAILURE_CHANCE:
        base: 3
        per-level: -.01
        min: 1
        max: 100

# How much decimal places the different stats 
# display in the GUIs (e.g in player stats).
# Use # to show a decimal, or nothing if there is no decimal
# Use 0 to display the decimal anyway (even if 0)
# https://docs.oracle.com/javase/7/docs/api/java/text/DecimalFormat.html
decimal-format:
    ATTACK_DAMAGE: '0.#'
    ATTACK_SPEED: '0.#'
    MAX_HEALTH: '0.#'
    MOVEMENT_SPEED: '0.##'
    ARMOR: '0.#'
    ARMOR_TOUGHNESS: '0.###'
    SPEED_MALUS_REDUCTION: '0.#'
    KNOCKBACK_RESISTANCE: '0.##'
    HEALTH_REGENERATION: '0.##'
    MAX_MANA: '0.#'
    MANA_REGENERATION: '0.##'
    MAX_STELLIUM: '0.#'
    STELLIUM_REGENERATION: '0.##'
    FISHING_STRENGTH: '0.#'
    CRITICAL_FISHING_CHANCE: '0.#'
    CRITICAL_FISHING_FAILURE_CHANCE: '0.#'

# How coefficients work: the higher the coefficient, the higher the chance is
# for the enchant to be the one applied when a tool levels up.
#
# Chance of an enchant being chosen: <its-coefficient> / <sum-of-all-enchant-coefficients>
#
# e.g a fishing rod has these potential enchantments:
# - fishing strength, coef of 3
# - crit fishing chance, coef of 1
# - crit failure chance, coef of 1
# then, we have:
# - fishing strength has 3 chances out of 5 to be selected
# - crit fishing chance has 1 chance out of 5 to be selected
# - crit fishing chance has 1 chance out of 5 to be selected
#
# The enchant value is calculated using the 'base' value and the 'offset' value.
# The final value corresponds to the base value, PLUS some random number between
# -offset and offset, which means we have this inequation:
# (base) - (offset) < (final_value) < (base) + (offset)
#
# e.g fishing strength is the enchant chosen, with a base value of 3 and an offset of 1
# The enchant value will be a random number between (3 - 1) and (3 + 1), so between 2 and 4.
tool-enchants:
    FISHING:
        FISHING_STRENGTH:
            coef: 5
            base: 2
            offset: 1
        CRITICAL_FISHING_CHANCE:
            coef: 1
            base: 1
            offset: 0.5
        CRITICAL_FISHING_FAILURE_CHANCE:
            coef: 1
            base: 1
            offset: 0.5
        DURABILITY_USE_RATE:
            coef: 1
            base: 2
            offset: .4
    MINING:
        DURABILITY_USE_RATE:
            coef: 1
            base: 2
            offset: .4
        FORTUNE:
            coef: 1
            base: 2
            offset: .4
        GATHERING_HASTE:
            coef: 1
            base: 2
            offset: .4
    WOODCUTTING:
        DURABILITY_USE_RATE:
            coef: 1
            base: 2
            offset: .4
        GATHERING_HASTE:
            coef: 1
            base: 2
            offset: .4
    FARMING:
        DURABILITY_USE_RATE:
            coef: 1
            base: 2
            offset: .4
        LUCK_OF_THE_FIELD:
            coef: 1
            base: 2
            offset: .4


enchant-format:
    FISHING_CHANCE: '&c+{value}% Fishing Chance'
    CRITICAL_FISHING_CHANCE: '&c+{value}% Crit Fishing Chance'
    CRITICAL_FAILURE_CHANCE: '&c-{value}% Crit Failure Chance'
    DURABILITY_USE_RATE: '&c-{value}% Durability Use Rate'
    FORTUNE: '&c+{value}% Loot Fortune'
    GATHERING_HASTE: '&c+{value}% Gathering Haste'
    LUCK_OF_THE_FIELD: '&c+{value}% Luck of the Field'

```
# Stats List
This file may look scary at first, but I promise you it is not all that. Lets break it down.

The "default" section with all of the player statistics under it handles the base statistics for all players and classes, unless it is overridden by a classes attributes specifically. The default config gives you vanilla values for everything, except our new custom attributes.

* ATTACK_DAMAGE

Attack Damage is the base stat for how much damage you deal. You can modify its per level if you want the player to get stronger on levelup. I recommend starting with low values as you raise this, so people do not become hulk.

* ATTACK_SPEED

Attack Speed is the base stat for how fast/slow the attack cooldown is. This is obviously changed by most weapons. You can modify its per level value if people should attack faster as they level up. This is described as Attacks Per Second, so by default with your first you can attack 4 times per second. A higher number is faster attacks.

* MAX_HEALTH

Max Health is the base stat for how much health a player has. 20 health, is 10 hearts, which is default for minecraft. You can modify its per level to gain more health as you level up.

* MOVEMENT_SPEED

Movement Speed is the base stat for how fast your character moves (WALKING SPEED). Base is .2, just like vanilla minecraft. A higher value will move faster. Beware, high values can make you SUPER SONIC. Modify the per level if players should get faster on levelup.

* SPEED_MALUS_REDUCTION

Speed Malus Reduction is one of our custom stats. In config.yml you can edit what armors slow you down by wearing them, sort of like an item weight. This reduction will offset that effect. Therefore if you want strong classes to not get weighed down by heavy armor, you should give them Speed Malus Reduction. You can increase this per level as well.

* KNOCKBACK_RESISTANCE

Knockback Resistance will modify how much knockback you take. You may modify it from 0 as well, and change per level.

* HEALTH_REGENERATION

MMOCore rewrites vanilla health regen to be better and more reliable with plugins like MMOItems. You can edit this value (.1 is equivalent to 10%), and change it per level. When editing this value please use very small numbers until you figure it out otherwise you will have insta regen.

* MAX_MANA

A custom MMOCore stat that introduces Mana to your server. Max mana is 20 by default, but you can set to 0 if you don't want players to have mana. You can also increase this per level.

* MANA_REGENERATION

A custom MMOCore stat that changes how fast mana regens. By default it is .166, with a slight jump as you level up each time. You may change this to be faster or slower as you wish.

* MAX_STELLIUM

A custom MMOCore stat that introduces another virtual essence to your server. Stellium will be described more in another wiki page, but stellium is fuel for waypoints, and is meant to be a much slower regenning mana. This acts the same as mana with max stellium and stellium regeneration rate.

* STELLIUM_REGENERATION

A custom MMOCore stat that changes how fast Stellium regens. By defailt it is .01 (much slower than mana). This can be changed as well. Remember, Stellium is fuel for Waypoints! **If you don't use waypoints on your server, you don't need to use stellium**.

# Other Options

* FISHING_STRENGTH

With our rewritten custom fishing mechanic, now different fish can take longer to reel in, and even pull you into the water. Fishing Strength affects the amount of tugs but default you offset from the fishing config. By default, you start with 0 fishing strength but gain 0.3 every level. You can also set a min and max value!

* CRITICAL_FISHING_CHANCE

Another fishing mechanic stat, this is the chance that you will instantly catch the fish instead of having to tug. Same as fishing strength, a 5 value is a 5% chance. Same options as fishing strength as well.

* CRITICAL_FISHING_FAILURE_CHANCE

Another fishing mechanic stat, sometimes the fish is too strong for you and will pull you in! By default, there is a 3% chance of this happening, and then every level that chance goes down by .01 (as defined by the negative value). There is a min and max as well.

#Tool Enchants

Instead of restating how coefficients work, you can just read the config file comments. It is explained well.

```
# How coefficients work: the higher the coefficient, the higher the chance is
# for the enchant to be the one applied when a tool levels up.
#
# Chance of an enchant being chosen: <its-coefficient> / <sum-of-all-enchant-coefficients>
#
# e.g a fishing rod has these potential enchantments:
# - fishing strength, coef of 3
# - crit fishing chance, coef of 1
# - crit failure chance, coef of 1
# then, we have:
# - fishing strength has 3 chances out of 5 to be selected
# - crit fishing chance has 1 chance out of 5 to be selected
# - crit fishing chance has 1 chance out of 5 to be selected
#
# The enchant value is calculated using the 'base' value and the 'offset' value.
# The final value corresponds to the base value, PLUS some random number between
# -offset and offset, which means we have this inequation:
# (base) - (offset) < (final_value) < (base) + (offset)
#
# e.g fishing strength is the enchant chosen, with a base value of 3 and an offset of 1
# The enchant value will be a random number between (3 - 1) and (3 + 1), so between 2 and 4.
```

The custom enchants are only for custom MMOCore tools, and by default are given to a tool as it levels up to a certain threshhold. The custom enchants are very basic at the launch of the plugin.

* Fishing Strength will add more fishing strength.
* Critical Fishing chance will add more chance to instantly catch fish.
* Critical Fishing Failure Chance will help offset the chance of being pulled in.
* Durability Use Rate will act like unbreaking.
* Fortune will have the chance to get more drops when mining (only works with MMOCore block restrictions and custom drop tables.)
* Gathering Haste acts like efficiency.
* Luck of the Field acts like fortune, for crops.

#Enchant Formats

The enchant formats section is like a lang file for how the enchants are displayed on the tools.

