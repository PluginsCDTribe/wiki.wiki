Lootsplosion is a cool RPG feature which lets you make drops for MythicMobs bosses or mobs fly out of the mob when killed. This option can be enabled and setup in the main plugin config file:
```
# Offset is the distance traveled on X and Y coordinates
# Height is the Y velocity coordinate. Lootsplosions
# only trigger with MythicMobs monsters.
lootsplosion:
    enabled: true
    offset: .4
    height: .5
```

You can setup the horizontal and vertical velocity at which the items will fly out the mob when dropped. `offset` corresponds to the X velocity, `height` corresponds to vertical.