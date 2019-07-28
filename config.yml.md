# General

This is the main configuration file where large settings are changed.

# Default Config

```
# Wearing heavy pieces of armors reduces
# your movement speed by a specific amount,
# relative to your current move speed.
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

# The list of all worlds which the BLOCK REGEN and
# MINING RESTRICTIONS features apply in. Block drop
# tables apply in any world.
custom-mine-world-white-list:
- world
- world2
- world1

# Offset is the distance traveled on X and Y coordinates
# Height is the Y velocity coordinate. Lootsplosions
# only trigger with MythicMobs monsters.
# Requires a SERVER reload when changed.
lootsplosion:
    enabled: true
    mmoitems-color: true
    offset: .2
    height: .6

party:

    # Edit party buffs here.
    buff:
        health-regen: 3
        experience: 5
    
    # Prefix you need to put in the chat
    # to talk in the party chat.
    chat-prefix: '@'

# Enable Smithing, Alchemy and Smelting. These three professions
# currently require MMOItems. Smithing has a custom anvil menu.
# These three professions also ENTIRELY override Minecraft
# default brewing stand, anvil and furnace recipes.
# Requires a SERVER reload when changed.
enable-mmoitems-professions: false

# Enable this open to override vanilla EXP and display
# level progress on the vanilla experience bar.
# Requires a SERVER reload when changed.
override-vanilla-exp: true

# Allows to scale health up/down to a specific
# amount so extra health does not fill up the screen.
# Requires a SERVER reload when changed.
health-scale:
    enabled: true
    scale: 40

# Players can swap their hotbar with the 9 inventory slots
# right above it by pressing [swap items] while crouching.
hotbar-swap: true

# Use this option if you're having issue with Anvil GUIs.
# This replaces anvil inputs by chat inputs.
use-chat-input: true
```