**Block regen** lets you configure specific blocks which regenerate whenever mined. This is a really useful RPG tool since you will no longer have to worry about the _limited_ resources of a survival open world. If you don't use the [[block restrictions|restrictions.yml]] for a certain world (config.yml), then these **regen settings won't be used in that world.** This setting is good for people with survival worlds who don't want to use the custom block restrictions.

MMOCore also lets you completely override vanilla block drop tables and add complex drop tables with custom items and MMOItems support. You can also entirely disable vanilla drops for every block.

You can setup regenerating blocks and block drop tables in **ANY** profession config file, however we will be having a look at the Mining profession block drop tables (ores, stone).
![](https://i.imgur.com/xiL4NX0.gif)

## Config example: /professions/mining.yml

```
on-mine:
    EMERALD_ORE:
        drop-table:
            items:
            - 'vanilla{type=EMERALD} 1 1-9'
        vanilla-drops: false
        regen:
            time: 2000
            temp-block: STONE
        triggers:
        - 'exp{profession=mining;amount=32}'

    DIAMOND_ORE:

        # Refer to drop-tables.yml
        # The drop table used by the block.
        drop-table:
            items:
            - 'vanilla{type=DIAMOND} 1 1-3'
           # - 'mmoitem{type=material;id=RARE_DIAMOND} .1 1-3'
           # - 'droptable{id=other-drop-table} .1'
        
        # Triggers when destroying the block, can
        # be used to give exp to a player!
        triggers:
        - 'exp{profession=mining;amount=20}'
        
        # Set to false if you want to disable vanila drops.
        vanilla-drops: false
        
        regen:
        
            # Ticks the block takes to appear again
            time: 2000
            
            # The temporary block which shows
            # during the block regen time.
            #
            # !! Warning !!
            # When using the temp-block option, make sure you choose
            # one temp block and don't use it anywhere else in the
            # configuration so that block regens do not affect each other
            temp-block: STONE
```

* **DIAMOND_ORE**\
This determines what block is affected when broken.

* **drop-table**\
This determines what drop table to call when the defined block is broken. It can either be a totally new drop table, or the ID of another drop table, which you set up previously, using the **/drop-tables** folder.

* **regen-time**\
This is the time in ticks before the block reverts back to its defined block, in this case it is diamond ore.

* **temp-block**\
This is the block that is placed while the main block is regenerating.

So in this example, when a diamond ore is broken, it will call upon the specified drop table, and it will turn into **stone**. It will revert back to diamond ore and become mineable again after **2000 ticks** i.e 1 minute and 40 seconds.