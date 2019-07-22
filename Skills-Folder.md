# General

The skills folder houses all of the skills that come with the plugin. All of the skills are hardcoded into the plugin jar. If you do not want to use a skill, simply do not assign it to a class.

Each skill has its own YML file where you can edit the lore and how it looks in the /skills menu. It is best to only edit the plain words, and not try and mess with the value placeholders.

At this current time, there is no "create your own skill" system, **but we have decided the coolest thing to do is to allow MythicMobs skills to become MMOCore skills. This will effectively replace the need for SkillAPI, or any other skill creation plugins. You will be able to utilize the default skills that we have and continue to add, while creating hundreds of your own skills through MythicMobs syntax. More information on that to come.**

# Example Skill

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

For each skill you can edit the display name, how it looks in the /skills, and then all of its modifiers. The base option is how much damage/value it will have by default, and then per-level is what it will change by each time you level up the skill using skill points. There is a max and minimum for these values as well.