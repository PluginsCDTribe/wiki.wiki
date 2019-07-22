# General

items.yml is a configuration/customization file for tons of GUIs and messages.

This wiki page may get outdated frequently as the lang file updates and more things are added, but it's not a complicated file. You simply edit how you want the things to look. 

Most of these items are from the /p, /profess, /waypoints, Bank, Anvil, /friend, /party, /skills menus. 

**Something important to note is that you will need to use the placeholders like they are in the default template. If you want to display the proper thing, check the default template to see the built in placeholders. All of them are used in the default items.yml.**

# Default Configuration (Will update as much as possible)

```
FISHING_PROFESSION:
    item: FISHING_ROD
    name: '&a{profession}'
    lore:
    - ''
    - '&7Current Level: &e{level}'
    - '&8[&e{progress}&8] &e{percent}%'
    - ''
    - '&7&oFishing may give you unique drops you'
    - '&7&ocan''t find anywhere else. The more you'
    - '&7&ofish, the easier it becomes to find these.'
    - ''
    - '&7Fishing Strength: &c{fish_strength}%'
    - '&7Crit Fishing Rate: &c{crit_fish_chance}%'
    - '&7Crit Failure Rate: &c{crit_fish_fail_chance}%'

MINING_PROFESSION:
    item: IRON_PICKAXE
    name: '&a{profession}'
    lore:
    - ''
    - '&7Current Level: &e{level}'
    - '&8[&e{progress}&8] &e{percent}%'
    - ''
    - '&7&oMining unlocks rare ores and raw materials.'
    - '&7&oThis is vital to your rise in power and strength,'
    - '&7&omine frequently for unique and rare drops.'

SMITHING_PROFESSION:
    item: ANVIL
    name: '&a{profession}'
    lore:
    - ''
    - '&7Current Level: &e{level}'
    - '&8[&e{progress}&8] &e{percent}%'
    - ''
    - '&7&oThis lore is supposed to explain in a'
    - '&7&ofew lines how the server makes this profession'
    - '&7&ounique, and how it is beneficial for players.'

ALCHEMY_PROFESSION:
    item: BREWING_STAND
    name: '&a{profession}'
    lore:
    - ''
    - '&7Current Level: &e{level}'
    - '&8[&e{progress}&8] &e{percent}%'
    - ''
    - '&7&oIn a world where you are no longer limited to'
    - '&7&osimple potions, try learning tons of new brewing'
    - '&7&orecipes to give yourself the edge on the battlefield.'

WOODCUTTING_PROFESSION:
    item: IRON_AXE
    name: '&a{profession}'
    lore:
    - ''
    - '&7Current Level: &e{level}'
    - '&8[&e{progress}&8] &e{percent}%'
    - ''
    - '&7&oThough it may seem like a boring task, woodcutting'
    - '&7&ois vital to obtaining materials used for crafting and trade,'
    - '&7&oand will help give you the upper hand in the arcane ways.'

FARMING_PROFESSION:
    item: IRON_HOE
    name: '&a{profession}'
    lore:
    - ''
    - '&7Current Level: &e{level}'
    - '&8[&e{progress}&8] &e{percent}%'
    - ''
    - '&7&oWith tons of new food and consumable recipes,'
    - '&7&oyou will need to stay on top of the crops in order'
    - '&7&oto obtain the best food and drinks to keep yourself healthy.'

BACK_TO_PROFESS_SELECTION:
    item: RED_STAINED_GLASS_PANE
    name: '&aBack to Class Selection'
    lore: {}

PROFILE_ITEM:
    item: PLAYER_HEAD
    name: '&e{player}'
    lore:
    - ''
    - '&7Current Level: &e{level}'
    - '&7Progression: &e{exp} / {next_level}'
    - '&8[&e{progress}&8] &e{percent}%'
    - '&7Skill Points: &6{skill_points}'
    - ''
    - '&7Current Class: &c{profess}'
    - '&7Class Points: &c{profess_points}'

PREVIOUS_PAGE:
    item: ARROW
    name: '&aPrevious'
    lore: {}

NEXT_PAGE:
    item: ARROW
    name: '&aNext'
    lore: {}

OFFSET_PREVIOUS:
    item: PLAYER_HEAD
    texture: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYmQ2OWUwNmU1ZGFkZmQ4NGU1ZjNkMWMyMTA2M2YyNTUzYjJmYTk0NWVlMWQ0ZDcxNTJmZGM1NDI1YmMxMmE5In19fQ==
    name: '&aPrevious'
    lore: {}

OFFSET_NEXT:
    item: PLAYER_HEAD
    texture: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMTliZjMyOTJlMTI2YTEwNWI1NGViYTcxM2FhMWIxNTJkNTQxYTFkODkzODgyOWM1NjM2NGQxNzhlZDIyYmYifX19
    name: '&aNext'
    lore: {}

WAYPOINT_ITEM:
    item: GRAY_DYE
    name: '&a{waypoint}'
    lore:
    - '&7&oClick to teleport to this'
    - '&7&owaypoint for &b&o{stellium} &7&ostellium.'

GOLD_COIN:
    item: GOLD_NUGGET
    name: '&6Gold Coin'
    lore:
    - '&eWorth: 1g'

NOTE:
    item: PAPER
    name: '&6Note'
    lore:
    - '&eWorth: {worth}g'

DEPOSIT_ITEM:
    item: BOOK
    name: '&aDeposit {worth}g'
    lore: {}

GOLD_POUCH:
    item: LEATHER
    name: '&fGold Pouch'
    lore:
    - '&7Right-Click to open.'

MOB_GOLD_POUCH:
    item: LEATHER
    name: '&fGold Pouch'
    lore:
    - '&7Right-Click to open.'

ANVIL_FILL:
    item: DIAMOND_HOE
    damage: 15
    lore: {}
    name: '&a'

ANVIL_ARROW:
    item: DIAMOND_HOE
    damage: 16
    lore: {}
    name: '&a'

ANVIL_PLUS:
    item: DIAMOND_HOE
    damage: 17
    lore: {}
    name: '&a'

APPLY_TOOL_GEM:
    item: LIME_STAINED_GLASS_PANE
    lore: {}
    name: '&aClick to apply a random enchant!'

OFFLINE_FRIEND:
    item: PLAYER_HEAD
    name: '&c[Offline] &f{name}'
    lore:
    - '&7Last Seen: {last_seen} ago'
    - ''
    - '&cRight click to remove.'

ONLINE_FRIEND:
    item: PLAYER_HEAD
    name: '&a[Online] &f{name}'
    lore:
    - '&7Level {level} {class}'
    - '&7Online Since: {online_since}'
    - ''
    - '&cRight click to remove.'

NO_FRIEND:
    item: GRAY_STAINED_GLASS_PANE
    name: '&cNo Friend'
    lore: {}
    
NEW_FRIEND_REQUEST:
    item: WRITABLE_BOOK
    name: '&aNew Friend Request'
    lore: {}
    
NEW_PARTY_INVITE:
    item: WRITABLE_BOOK
    name: '&aInvite a player'
    lore: {}

ONLINE_PARTY_MEMBER_OWNER:
    item: PLAYER_HEAD
    name: '&f{name}'
    lore:
    - '&7Level {level} {class}'
    - '&7Online Since: {online_since}'
    - ''
    - '&cRight click to kick him.'

PARTY_MEMBER:
    item: PLAYER_HEAD
    name: '&f{name}'
    lore:
    - '&7Level {level} {class}'
    - '&7Online Since: {online_since}'

NO_PARTY_MEMBER:
    item: GRAY_STAINED_GLASS_PANE
    name: '&cNo Member'
    lore: {}

LEAVE_PARTY:
    item: REDSTONE
    name: '&cLeave Party'
    lore: {}

PARTY_MORALE:
    item: CAKE
    name: '&aParty Morale'
    lore:
    - '&7&oPlaying with your friends'
    - '&7&ogreatly encourages you!'
    - ''
    - '&7Party Bonuses ({count}):'
    - '&8- +{exp}% Party EXP!'
    - '&8- +{regen}% Health Regeneration'

BOOSTER_DISPLAY:
    item: EXPERIENCE_BOTTLE
    name: '&aEXP Boost'
    lore:
    - '&7Amount: &6+{value}%'
    - '&7Time left: &6{left}'
    - '&7'
    - '&eStarted by {author}'

NO_BOOSTER:
    item: GRAY_STAINED_GLASS_PANE
    name: '&cNo Booster'
    lore: {}

UPGRADE_SKILL:
    item: GREEN_STAINED_GLASS_PANE
    name: '&a&lUPGRADE {skill}'
    lore:
    - '&7Costs 1 skill point.'

SKILL_SLOT:
    item: GRAY_DYE
    name: '&aSkill Slot {slot}'
    lore:
    - '&7Current Skill: &6{skill}'
    - ''
    - '&7&oRemember you can cast this spell'
    - '&7&oby pressing [F] followed by [{index}].'
    - ''
    - '&e► Left click to bind {selected}.'
    - '&e► Right click to unbind.'
```