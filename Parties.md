Parties are a basic system built into MMOCore where you and up to 7 friends can party up for extra boosts and information! This system is a great groundwork for party integration into other plugins such as DungeonsXL. More updates will come to parties as well.

## How to use
To begin, you can type the /party command. If you are not already in a party, it will ask you if you want to create one.\
![](https://i.imgur.com/ON6yehs.png)

After that, you will be brought into the main party GUI. Inside the GUI is where you will invite your friends, and see the information on the party. By default, parties give a slight regeneration and experience boost.\
![](https://i.imgur.com/7Vx1Ld2.png)

## Party Buffs
The more players are in your party, the more party buffs you will get. Party buffs are completely configurable in the config.yml. These buffs are displayed on a special cake item which pops up in the player stats GUI when you are in a party!
```
party:

    # Edit party buffs here. You may
    # add as many stats as you want.
    buff:
        health-regeneration: 3
        additional-experience: 5
    
    # Prefix you need to put in the chat
    # to talk in the party chat.
    chat-prefix: '@'
```