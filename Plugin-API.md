## Player data
Player data is stored inside `PlayerData` instances which can be manipulated and accessed using static methods from that class: `PlayerData#get(UUID/Player)`. You can modify the player class, level, party, skill data, quest data, and many more. Player data is loaded sync when the player joins, on event priority NORMAL.

## Damage API
There is sometimes no way of differenciating a melee attack from a skill attack, however some MMOCore skills only trigger on melee or magic damage... Therefore it is important for **any plugin which damages entities** to tell MMOCore what type of damage this is. This damage registration is done via _DamageHandler_'s. The _DamageHandler_ interface has two methods to override which are `isCustomDamaged(Entity)` and `getCustomDamage(Entity)`.

The `isCustomDamaged(Entity)` method should return if the entity is being damaged using a custom plugin damage system. This method is called on _EntityDamageByEntityEvent_'s therefore the information about custom damage must have been cached before this method is called i.e before the event is called.

The `getCustomDamage(Entity)` should return information about the custom damage, stored inside a _DamageInfo_ instance. This _DamageInfo_ instance contains two different informations: the **damage type (physical, magical or weapon)** and the **amount of damage**. You can create a new _DamageInfo_ instance by using this constructor: `new DamageInfo(DamageType, Double)`.

---

Any `Damageable#damage(double, Entity)` method will call an EntityDamageByEntityEvent when called, therefore you **must** register the damage info before using this method. MMOCore and MMOItems both store custom damage info in an hash map using a _DamagerManager_, with entity IDs as keys and DamageInfo instances as values. This map is cleared automatically when the EntityDamageByEntityEvent is called, on event priority MONITOR so all the checks can be ran before the info is cleared. Heroes API utilizes something similar for spell targets.

Once you have the _DamageHandler_ instance setup, you must register it in MMOCore. To do that, simply call this method when your plugin is enabling: `RPG.plugin.damageHandlers.add(yourDamageHandler)`. This method adds your damageHandler to a list of damage handlers.\
Every time MMOCore detects a damage event, it goes through the damage handlers list and tries to find the plugin which is responsible of the custom damage. If it cannot find any, the **attack will be considered a weapon attack**.