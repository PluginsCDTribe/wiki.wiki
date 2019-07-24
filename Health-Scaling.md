Health scaling is a small sized RPG feature which makes the player health bar always display the same amount of hearts (while still having extra max. health). When scaling your health to 40 (default value), the player health bar will always display 2 rows (`2 * 20`) of hearts.

## Without Health Scale
![](https://i.imgur.com/2wl2fpg.png)

## With Health Scale
![](https://i.imgur.com/BNrYOoG.png)

## Health scale config
You can configurate the health scale feature in the main plugin config file. It is pretty self explanatory:
```
# Allows to scale health up/down to a specific amount
# so extra max health does not fill up the screen.
health-scale:
    enabled: true
    scale: 40
```