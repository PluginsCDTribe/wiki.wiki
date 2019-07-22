# General

This is the main configuration file for the plugin. But as you may know, many config options are dealt with in their respective yml file. Deleting this file will cause it to regenerate its default.

# Default Config

```
# The delay players have to wait to choose their class again.
# It is set to one week by default. Once players change their
# class, they cannot go back and loose their exp/level/skills.
# The cooldown is in minutes, so a day is 64 * 60 = 1440 minutes.
# Default is 2 weeks.
selection-cooldown: 10080

# Wearing heavy pieces of armors reduces your movement speed
# by a specific amount.
heavy-armors:

    # The movement speed reduction in % for each heavy armor piece worn.
    speed-malus: 5.0
    
    # The list of heavy armor pieces. By default gold is not
    # considered a heavy armor to incite players to use this armor set.
    list:
    - DIAMOND_HELMET
    - DIAMOND_CHESTPLATE
    - DIAMOND_LEGGINGS
    - DIAMOND_BOOTS
    - IRON_HELMET
    - IRON_CHESTPLATE
    - IRON_LEGGINGS
    - IRON_BOOTS

# The list of all worlds which the mining features apply in i.e
# block drop tables, item restrictions and block regen.
custom-mine-world-white-list:
- world
- world2
- world1

# Offset is the distance traveled on X and Y coordinates
# Height is the Y velocity coordinate
lootsplosion:
    offset: .4
    height: .5

```

# Going over the config options

* Selection-cooldown

This is the time in between each class selection that players must wait to change. When they change their class it will reset their level and skills, so this should not be done willy-nilly. Another limiting option to class changes is profess points, which are talked about in the classes features wiki page.

* Heavy armors

This config section defines the amount of movement speed reduction, and which armors give movement speed reduction. This acts as a lightweight item weight system. The "speed-malus" option is the % that you are slowed down per piece of armor in the list. The "list" section defines which armor pieces give the effect.

* custom-mine-world-white-list

This section lets you choose which worlds the MMOCore mining features apply to. This includes the blocks.yml drops, the item restrictions and the block regen features.

* lootsplosion

A personal favorite of mine, this config option lets you change the amount that items are flung on the X and Y coordinate when a mob is killed. This effect is really cool when killing bosses and you want 10 cool items to go randomly flying out of the mob. 