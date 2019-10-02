## Overview

Due to popular demand, one of MMOCores trademark features is its customizable class system! Setting up classes and giving them statistics is detailed in the [[Classes Folder]] section of the wiki.

Our class system aims to provide a completely user determined class creation system that looks good and works good. We have picked up where other plugins have been abandoned!

In order to bring up the class selection menu, you type /profess.
![Profess Menu](https://i.imgur.com/xoM064u.gif)

## Class Points :id=class-point
In order to pick a class (or change classes) you will need a class point. You get these via admin command. With this versatile command, the server administrators can hand out class points however they choose.

![Class Points](https://i.imgur.com/23FPfq6.png)

Classes are cool in order to tie in with MMOItems or other plugins in order to do class restrictions and class bonuses! MMOItems has class and level restrictions built into all of its items, and its crafting stations! Your creativity is the limit.

The default class is human, and that is what players are initially. They will not be able to gain experience or level up in this class. 

**More info on how to setup the classes folder [[here|Classes-Folder]].**

## Event Triggers
Event triggers can be used to perform specific actions when specific events take place. For instance, they can be used to create leveling rewards when a player levels up, or to give Rage to the Warrior when he deals melee damage. Here is the default event triggers config from the Warrior class.
![](https://i.imgur.com/k6DyiWO.png)

The two first event triggers gives 2 to 3 mana (or rage in the case of the Warrior) to any player whose class is Warrior, whenever he deals **both** physical and melee damage. The third event trigger gives 1 skill point to the warrior whenever he levels up his main class (utilizing the skill point /mmocore admin command).

Available triggers can be visualized [[here|Quest-Folder]], scroll all the way down.

### Available Events
- `level-up`
- `level-up-<profession-id>` e.g `level-up-mining`
- `melee-damage`
- `physical-damage`
- `magic-damage`
- `class-chosen`