## General

The skills folder houses all of the skills that come with the plugin. All of the skills are hardcoded into the plugin jar. If you do not want to use a skill, simply do not assign it to a class.

Each skill has its own YML file where you can edit the lore and how it looks in the /skills menu. It is best to only edit the plain words, and not try and mess with the value placeholders.

At this current time, there is no "create your own skill" system, **but we have decided the coolest thing to do is to allow MythicMobs skills to become MMOCore skills. This will effectively replace the need for SkillAPI, or any other skill creation plugins. You will be able to utilize the default skills that we have and continue to add, while creating hundreds of your own skills through MythicMobs syntax.**

## Example Skill

```
name: Fire Storm
lore:
- Casts a flurry of 6 fire projectiles onto
- nearby enemies, proritizing the initial
- target. Each projectile deals &c{damage} &7damage
- and ignite the target for &c{ignite} &7seconds.
- ''
- '&e{cooldown}s Cooldown'
- '&9Costs {mana} Mana'
damage:
  base: 5.0
  per-level: 3.0
ignite:
  base: 2.0
  per-level: 0.1
mana:
  base: 15.0
  per-level: 2.0
cooldown:
  base: 5.0
  per-level: -0.1
  max: 5.0
  min: 1.0
```

This is an example skill showing the name option, lore, and several attribute modifiers.

For each skill you can edit the display name, how it looks in the /skills, and then all of its modifiers. The base option is how much damage/value it will have by default, and then per-level is what it will change by each time you level up the skill using skill points. There is a max and minimum for these values as well, that way you can't have a -2sec cooldown.\
![](https://i.imgur.com/PhIpbOr.png)

## Binding MythicMobs skills to MMOCore skills
MMOCore currently does not have that many default player skills. **However** there is an option to create active MMOCore skills using the MythicMobs (premium or free) skill creation system. This gives you endless possibilities for MMOCore player skills.

In order to create a MMOCore skill using a MM skill, you need to setup one YAML configuration file (the file name will correspond to the MMOCore skill ID) in the /skills/mythic-mobs folder. Here is the config template:
```
# The internal name of the MM skill
mythicmobs-skill-id: IceBolt

# Display options
name: Ice Bolt
lore:
- 'Shoots a deadly ice bolt which'
- 'deals &b{damage} &7damage and slows'
- 'your target down for &b{slow} &7seconds.'
- ''
- '&e{cooldown}s Cooldown'
material: ICE

# Ability modifiers
cooldown:
    base: 3.0
    per-level: -0.1
    max: 3.0
    min: 1.0
damage:
    base: 6
    per-level: 3
slow:
    base: 3
    per-level: 1
```
As you can see, the skill display options and modifiers have the same format as with default MMOCore abilities. However, since you are registering a new skill which has no effect when cast, you need to link it to a MythicMobs skill, using the `mythicmobs-skill-id` config option. Make sure you enter the exact MM skill internal name. At this point, MMOCore should start detecting your skill (if you give it to any class).\
![](https://i.imgur.com/eiQi7HA.png)

Once you have the MMOCore skill setup, head to your MythicMobs config and create your MM skill. We'll be using a wiki skill example called `Ice Bolt` which fires a damaging and slowing ice projectile.
```
IceBolt:
  Skills:
  - projectile{onTick=IceBolt-Tick;onHit=IceBolt-Hit;v=8;i=1;hR=1;vR=1} @targetLocation
IceBolt-Tick:
  Skills:
  - effect:particles{p=snowballpoof;amount=20;speed=0;hS=0.2;vS=0.2} @origin
IceBolt-Hit:
  Skills:
  - damage{a=10}
  - potion{type=SLOW;duration=100;lvl=2}
```
Right now, the skill always deal the same amount of damage since there are the following lines: `damage{a=10}` and `potion{type=SLOW;duration=100;lvl=2}`. With MythicMobs **Premium**, you can enter math formulas for the damage and effect duration/amplifier. These formulas can retrieve PAPI placeholders which allow MM skills to deal a different amount of damage, based on the placeholders.\
MMOCore adds a new PAPI placeholder called `%mmocore_mm_cache_<skill>_<modifier>%` which basically returns the value of the skill modifier. Therefore you can use this placeholder in the MM skills to apply the right amount of damage and effect duration:
* `damage{a="%mmocore_mm_cache_IceBolt_damage%"}`
* `potion{type=SLOW;duration="%mmocore_mm_cache_IceBolt_slow% * 20";lvl=2}`.\
Do not forget to multiply the duration by 20 since the MM input must be in ticks.

Since that system utilizes PAPI placeholders, **you must have PlaceholderAPI installed in order to use this feature!**

## MMOCore and MythicMobs skills via skill power
Free MythicMobs builds do not have the math formula option. The only way to make skill modifiers scale is to use **skill power** which is essentially a coefficient applied to specific skill values, like damage, projectile velocity, etc (more info on MM wiki).\
Therefore, there are only two skill modifiers you can setup in MMOCore, which are `cooldown` (handled w/ MMOCore) and `power` which corresponds to the MM skill power the skill will be cast with.
```
# The internal name of the MM skill
mythicmobs-skill-id: IceBolt

# Display options
name: Ice Bolt
lore:
- 'Shoots a deadly ice bolt which'
- 'deals 10 damage and slows'
- 'your target down for 4 seconds.'
- 'Skill Power: &b{power}'
- ''
- '&e{cooldown}s Cooldown'
material: ICE

# Ability modifiers
cooldown:
    base: 3.0
    per-level: -0.1
    max: 3.0
    min: 1.0
power:
    base: 1
    per-level: .3
```
![](https://i.imgur.com/ZQryC7f.png)