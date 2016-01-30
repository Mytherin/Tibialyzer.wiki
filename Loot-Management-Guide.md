Whenever you kill creatures in Tibia, Tibialyzer records the log messages. However, Tibialyzer can do more than only record the messages.

###### Displaying Loot

Command | Description
------------ | -------------
`loot@` | Displays the loot of the current hunt.
`loot@[huntname]` | Displays the loot of the specified hunt.

###### Modifying Loot

Command | Description
------------ | -------------
`reset@` | Clears the current hunt, removing all log messages.
`reset@[time]` | Deletes all log messages older than [time] minutes in the current hunt.
`delete@[creaturename]` | Deletes all loot from [creaturename] in the current hunt.
`delete@[killcount]` | Deletes all creatures with less than [killcount] kills in the current hunt.

###### Skinning Creatures

Command | Description
------------ | -------------
`skin@` | Adds a skin of the most-killed monster that is skinnable to the current hunt.
`skin@[creaturename]` | Adds a skin of [creaturename] to the current hunt.
`skin@[creaturename]@[count]` | Adds [count] skins of [creaturename] to the current hunt.

## Hunt Management
Tibialyzer records the loot you find in **Hunts**. A **Hunt** in Tibialyzer is an object that stores the loot you find. Hunts can be managed through on the **Hunting** page of Tibialyzer.

Whenever you kill a creature, the loot is added to the **active hunt** (or **current hunt**). You can switch which hunt is active by selecting a different hunt and pressing the `Set As Active Hunt` button. Alternatively, you can use the `switch@[huntname]` command. 

However, hunts have additional options. For each hunt, you can specify a set of creatures that are relevant to the hunt. These creatures are called **tracked creatures**. When one of these specified creatures is killed, special events can happen depending on the settings of the hunt.


Setting | Description
------------ | -------------
`Display All Creatures` | If this setting is disabled, and the `loot@` command is performed, any of the creatures that are **only** the loot of the tracked creatures is displayed. 
`Automatically active this hunt if tracked creature is killed.` | If any of the tracked creatures are killed, this hunt is set as the currently active hunt.
`Add tracked creatures to this hunt, even if hunt is not active` | If any of the tracked creatures are killed, the loot of the tracked creature is added to this hunt **in addition to** being added to the currently active hunt.

In addition to these settings relating to tracked creatures, hunts have the following settings/options.

Setting | Description
------------ | -------------
`Clear Hunt On Startup`|When Tibialyzer is started, all the loot is cleared from this hunt.
`Save Log To File`|Saves all the log messages of the hunt to a file. Log messages are messages in the form of `12:34 Loot of a deer: meat`.
`Import Log`|Clears the hunt, and replaces the current loot with log messages loaded from a file.
`Show Loot`|`loot@[huntname]`
`Clear Log`|`reset@[huntname]`

## Personal Usage
My personal usage of hunts is as follows. I have one Main Hunt. This hunt holds the loot of the current hunt I am on. I `reset@` this hunt every time I go back to town to resupply. 

In addition to the Main Hunt, I have several hunts to keep track of total kills of certain creatures. I have, for example, a `Demons` hunt that has `Demon` as tracked creature and the setting `Add tracked creatures to this hunt, even if hunt is not active` enabled. Whenever I kill a `Demon`, it is added to the `Demons` hunt. Using this hunt, I can keep track of my total loot of all demons, and look at it through the command `loot@demon`.
