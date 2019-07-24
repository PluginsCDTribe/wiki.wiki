# General

blocks.yml handles all of your custom drops and regen times for your world. This file is used to call the drop table, set the regen time, and set the temporary block. If you don't use the block restrictions for a certain world (config.yml), then these block settings won't be used in that world. This setting is good for people with survival worlds who don't want to use the custom block restrictions.

# Default Config

```
DIAMOND_ORE:

    # Refer to drop-tables.yml
    # The drop table used by the block.
    drop-table: diamond-drop-table
    
    # Ticks the block takes to appear again
    regen-time: 2000
    
    # The temporary block which shows
    # during the block regen time.
    temp-block: COBBLESTONE
```

* **DIAMOND_ORE**

This determines what block is affected when broken.

* **drop-table**

This determines what drop table to call when the defined block is broken.

* **regen-time**

This is the time in ticks before the block reverts back to its defined block, in this case it is diamond ore.

* **temp-block**

This is the unbreakable block that is placed while the main block is regenerating.


So in this example, when a diamond ore is broken, it will call upon the diamond-drop-table from drop-tables.yml, and it will turn into cobblestone. It will revert back to diamond ore and become mineable again after 2000 ticks.