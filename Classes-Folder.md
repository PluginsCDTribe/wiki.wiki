Each class is divided into it's own class file within the folder for organization and easy modification. You may create as many classes as you want, and you may modify/remove the default classes without worry. Creating new classes is as simple as copying the format from the default folders and giving it your own creative ideas.

## Default Classes
* Arcane Mage (Subclass Example of Mage)
* Human (Default Class for a new player)
* Mage 
* Marksman
* Paladin
* Rogue
* Warrior

## Configuration File Explanations

* Human.yml
```
display:
    name: 'Human'
options:
    default: true
    display: false
```

Human is by default the class that a new player will spawn in with. It's display will show "Human" when placeholders are used.

The default setting shows that it is the default class. You may only have 1 default class at a time.

The display setting shows that this class will not show up in the /profess menu. 

* Mage.yml
```
display:
    name: 'Mage'
    lore:
    - 'The Mage has mastered the power of the'
    - 'Arcanes, taking down any enemy on his path'
    - 'using powerful magic & ranged abilities.'
    - ''
    - '&8&lStrength'
    - '&7  Attack Damage: &c1 &7(+&c0&7)'
    - '&7  Attack Speed: &c4 &7(+&c0&7)'
    - '&7  Max Health: &c20 &7(+&c0&7)'
    - ''
    - '&8&lDexterity'
    - '&7  Knockback Resistance: &a0% &7(+&a0%&7)'
    - '&7  Movement Speed: &a20 &7(+&a0&7)'
    - '&7  Speed Malus Reduction: &a0% &7(+&a0%&7)'
    - ''
    - '&8&lIntellect'
    - '&7  Max Mana: &930 &7(+&91.3&7)'
    - '&7  Health Regen: &90.1 &7(+&90&7)'
    - '&7  Mana Regen: &90.166 &7(+&90&7)'
    item: BLAZE_POWDER

attributes:
    max-mana:
        base: 30
        per-level: 1.3

subclasses:
    ARCANE_MAGE: 10

skills:
    FIRE_STORM:
        level: 1
    POWER_MARK:
        level: 3
    FIREBALL:
        level: 5
    MINOR_HEALINGS:
        level: 6
    ICE_SPIKES:
        level: 8
    AMBERS:
        level: 9
    WEAKEN:
        level: 10
    WARP:
        level: 13
    GREATER_HEALINGS:
        level: 15
```

Mage is an example of a normal class. It is not a subclass, and it is not a default class. When you are making normal classes you do not need to include the options section like you do with the default one. By default, classes will show up in the /profess menu and not be default.

The "Display" section works the same way as it does with the default class, except now you can customize the lore that is displayed in the /profess menu. We have provided all classes a very extensive default lore setup, and you may simplify it as much as you want. **Something important to note:** When you are editing the lore and specifying things like "Attack Damage" and other attributes, **this will not actually change those attributes, this is just where you setup the lore**.

The "Item" option is what item the class is represented with in /profess.

The "Attributes" section is where you define what the actual base stats are for this class. **BY DEFAULT, ALL CLASSES WILL USE THE BASE STATS FROM STATS.YML, SO YOU DO NOT HAVE TO SPECIFY ANYTHING IN THE ATTRIBUTES SECTION IF YOU DON'T WANT THE CLASS TO HAVE SPECIAL BOOSTS**. Changing these attributes will override the stats.yml and give your class either a boost or a buff in the respective field. The base option is what the attribute will start at, and the per-level option is what the value will go up by per every level.

The "Subclasses" section is where you define if you want your class to be able to level up and unlock other classes at a certain level. With this default setup, a mage will unlock the Arcane Mage class when the player gets his mage class to level 10. This will then show up in the /profess menu. The Arcane Mage will not show up in /profess for all players, only for those who meet the class requirement.

The "Skills" section is where you determine what skills that class gets to use, and at what level. Very self explanatory, the skill name is defined first, with the level it is unlocked at below it.

* arcane-mage.yml

```
options:
    display: false
display:
    name: 'Arcane Mage'
    lore:
    - 'The Mage has mastered the power of the'
    - 'Arcanes, taking down any enemy on his path'
    - 'using powerful magic & ranged abilities.'
    - ''
    - '&8&lStrength'
    - '&7  Attack Damage: &c1 &7(+&c0&7)'
    - '&7  Attack Speed: &c4 &7(+&c0&7)'
    - '&7  Max Health: &c20 &7(+&c0&7)'
    - ''
    - '&8&lDexterity'
    - '&7  Knockback Resistance: &a0% &7(+&a0%&7)'
    - '&7  Movement Speed: &a20 &7(+&a0&7)'
    - '&7  Speed Malus Reduction: &a0% &7(+&a0%&7)'
    - ''
    - '&8&lIntellect'
    - '&7  Max Mana: &930 &7(+&91.3&7)'
    - '&7  Health Regen: &90.1 &7(+&90&7)'
    - '&7  Mana Regen: &90.166 &7(+&90&7)'
    item: BLAZE_POWDER
attributes:
    max-mana:
        base: 30
        per-level: 1.3
```

The Arcane Mage is a subclass of the mage class, unlocked at level 10. You MUST use the

```
options:
    display: false
```

When you are creating subclasses otherwise they WILL show up for everybody.

Nothing else is different for a subclass. Display, Attributes, Skills, etc are all setup the same.