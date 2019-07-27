## General

levels.txt is where you define the amount of EXP needed to go from level to level within MMOCore! These amounts are used in **player**, **professsion**, and **tool** levels _except tools only earn 40% of the player EXP._ Many plugins offer complicated formulas or restrictive level amounts, but not anymore.

## Default Config

[Click here to see levels.txt](https://imgur.com/a/vAq9PW9)

In this default example, you start at level 1, then you need 400 EXP for level 2, 600 EXP for level 3, and so on. You can create as many levels as you want this method.  If a player happens to go past the highest level setup in that file, the amount of EXP he needs in order to level up will always be the last value setup.

Something to note, each time you level up, your EXP resets to 0/(required XP), the EXP does not build on itself.