# General

The oh so popular quest feature is all setup within this config file. GUI editing and other features are planned down the road.

**We would like to say, upon release of the plugin the quests feature will not have as many triggers, conditions, etc as you all want! We will work hard on continuing to add suggestions as we get them, so don't get mad at us!** There are other quests plugins released that have more conditions and features, but none as clean and hook into the core as much as this module/file does.

# Default Config

```
tutorial:

    # Levels players must have in
    # order to unlock this quest.
    level-req:
        main: 10
        mining: 5
    
    # Quest name displayed in the quest menu.
    name: 'A Whole New World'
    
    # Quest lore displayed in the quest menu.
    lore:
    - 'This is the tutorial quest.'
    - 'Lore example...'
    - ''
    - '&eRewards:'
    - '&7► Wooden Tools'
    - '&7► Leather Armor'
    - '&7► 100 EXP'
    
    # Quests the player must finish
    # in order to unlock this one.
    parent: []
    
    # Cooldown in hours. Don't put any
    # to make the quest a one-time quest.
    # Put it to 0 to make it instantly redoable.
    delay: 12
    
    # Objectives the player needs to
    # complete. Once they're all complete,
    # the quest will end.
    objectives:
        1:
            type: 'clickon{} world 56 68 115 5'
            lore: 'Head to the camp.'
            triggers:
            - 'message{} &aGood job, now get some oak logs!'
            - 'sound{} ENTITY_EXPERIENCE_ORB_PICKUP 1 1'
        2:
            type: 'mine{} DIAMOND_ORE 3'
            lore: 'Get three oak logs!'
            triggers:
            - 'message{} &aGood job, now give these logs to the blacksmith.'
            - 'sound{} ENTITY_EXPERIENCE_ORB_PICKUP 1 1'
        3:
            type: 'getitem{} MATERIAL DIAMOND 3 0'
            lore: 'Give these oak logs to the blacksmith.'
            triggers:
            - 'message{} &aGood job, now talk to the blacksmith again to claim your weapons!'
            - 'sound{} ENTITY_EXPERIENCE_ORB_PICKUP 1 1'
        4:
            type: 'talkto{} 0'
            lore: 'Get your weapons from the blacksmith!'
            triggers:
            - 'message{} &aNow go kill 5 skeletal knights to finish tutorial!'
            - 'sound{} ENTITY_PLAYER_LEVELUP 1 1'
            - 'item{} SWORD CUTLASS'
        5:
            type: 'kill{} SkeletalKnight 5'
            lore: 'Kill 5 skeletal knights!'
            triggers:
            - 'message{} &a&lYou have successfully finished the tutorial!'
            - 'sound{} ENTITY_PLAYER_LEVELUP 1 1'
            - 'item{} SWORD CUTLASS'

quest2:
    name: 'The Beginning of an Adventure'
    lore:
    - 'Yet another quest example.'
    parent:
    - 'tutorial'
    objectives:
        1:
            type: 'goto{} world 120 46 652 10'
            lore: 'Head to the camp.'
            triggers:
            - 'command{} tellraw %player% {"text":"Good job!"}'
        2:
            type: 'talkto{} blacksmith_npc_name'
            lore: 'Go talk to the Blacksmith.'
            triggers:
            - 'command{} tellraw %player% {"text":"Blabla NPC told you to come see me...."}'
```

Quests are broken down into several parts.

First, you being with the name of the quest. In the config's example, the plugin name is Tutorial.

Following the name, you have the level-req feature. This determines what level the player needs to be in order to unlock the quest. Our default config sets it to level 10 main, and level 5 mining profession.

After that, you can set that name of the plugin that is displayed in the quest menu. The initial name that you set earlier is just for ID purposes in the config.

Next, you can set the lore of the quest that is displayed in the quest menu. Just a reminder, adding rewards here will not actually give rewards. It is just for show.

Next option is the parent option, this determines if there is another quest the player must finish in order to unlock the specific quest.

Next option is the cooldown on the quest. If you want it to be a one time quest, you put nothing in the option. If you want it to be instantly redoable, set it to 0. Otherwise, the cooldown is in hours.

Next, the quest file lets you put in the objectives. Objectives are what actually make up a quest. Inside of an objective you have the type, lore, and the triggers. "Type" is what determines what the player must do, "Lore" defines what the quest tells the player to do in the lore, and "Triggers" determine what happens when the player completes the "Type".

## List of Current Types:
* Click on a block (has a radius option)
* Mine certain blocks (amount option)
* Bring an item to an NPC (Citizens)
* Talk to an NPC (Citizens)
* Kill Mobs (MythicMobs support)
* Goto a certain area (radius option)

## List of Current Triggers:
* Message the player
* Execute a command
* Give a player an MMOItem/Item
* Play a sound

All of these types and triggers are shown in the default config with how to properly use them. When using the getitem or talkto type, the last number in the string is the ID of the citizen NPC.

"getitem{} MATERIAL DIAMOND 3 0" in this example, you are bringing 3 MMOItems diamonds to the NPC with the ID 0.