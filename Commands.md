![Commands](https://i.imgur.com/3957vpz.png)

# Commands Explained

* /rpg reload

Reloads the entire MMOCore plugin after editing config files or ingame gui editing. No need to restart your server or /reload.

* /rpg admin exp <player> <profession/main> <amount>

This is the command used to give EXP to players manually. You have parameters to specify what player, and then MAIN/MINING/WOODCUTTING/FARMING/FISHING/SMITHING/ALCHEMY, and then finally the amount.

* /rpg admin level <player> <profession/main> <amount>

This has the same paramaters as the EXP command, except you are automatically setting a player to a level with this one.

* /rpg admin profess-points <player> <amount>

This is the command used to give class points to a player so they may select/switch classes.

* /rpg admin skill-points <player> <amount>

This is the command used to give skill points to a player so they can level up their skills.

* /rpg admin reset <player>

Resets a players info. Class, level, EXP, etc.

* /rpg admin nocd <player>

Nocd stands for No Cooldown. This is a command used for admins to test skills without being affected by the cooldown.

* /rpg admin info <player>

Returns RPG info on a player. Class, level, exp, etc.

* /rpg booster create <profession/main> <extra> <length>

This command will activate an experience booster for the server. You can specify if its for main EXP or a specific profession. The extra paramater is how much extra % exp you gain while the booster is active. The length (in seconds) is how long the booster will last. **The best way to utilize these is to bind them to mmoitems consumables so players can get booster tokens and activate them for the server!**

* /rpg booster list

Lists active boosters. There is a queue if several people activate them.

* /rpg note <player> <worth>

Gives players a note worth x amount of money. Can be deposited into banks.

* /rpg coins <player> <amount>

Gives players gold coins based on the amount inputted. Can be deposited into banks.

* /rpg tool <profession> <player>

This is an important command used to give a fresh level 1 tool to the player. Valid profession inputs are Mining (Pickaxe), Farming (Hoe), Fishing (Rod), and Woodcutting (Axe)

* /rpg refreshpd <player>

Refreshes player data of a specific player.
