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

You can also delete individual log messages by going to the **Logs** tab, clicking on a log message under the **Log Messages** header and clicking the **Delete** key on your keyboard.

## Item Management
<img align="right" src="https://raw.githubusercontent.com/Mytherin/Tibialyzer/master/Images/itemview.png" alt="Item view of golden armor">
When hunting in Tibia, it is unlikely that you will pick up every single item that a creature drops. Certain items are simply not worth the effort of picking up and selling, and other items are too heavy to take with you. In Tibialyzer, you can specify which items you want to pick up and which you want to discard. Note that **discarding** items means that they will not show up in the `loot@` view.

You can specify for each individual item whether you want to pick it up or discard it. View an item using the `item@[itemname]` command and check or uncheck the `Pick Up Item` box.

You can also change the items you pick up based on the **gold/cap ratio**. The `gold/cap ratio` is determined by taking the value of an item, and dividing that by how much the item weighs. For example, the `gold/cap ratio` of a `plate armor` is `400 / 120 = 3.33`. 

In the **Database** tab, you can specify a `gold/cap discard ratio`. Any items with a `gold/cap ratio` below  this specified ratio will be discarded, and any items with a higher `gold/cap ratio` will be picked up. You can specify your own `gold/cap ratio`, or select one of the presets.

![database tab](https://raw.githubusercontent.com/Mytherin/Tibialyzer/master/Images/databasetab.png)

###### Convert To Gold
Certain items might be worth picking up, but will not look very interesting in a `loot@` screenshot. In addition to being able to specify whether or not you pick up specific items, you can also specify whether to **convert items to gold**. Any items that are **picked up** and **converted to gold** will not be individually displayed in the `loot@` view. Instead, their value will be added to the total gold you have found.

###### Raw and All Loot Display
When you take a look at the `loot@` screen, you will see three display options. `Normal`, `All` and `Raw`. 
- `Normal` respects both the `pick up` and `convert` flags.
- `All` ignores the `pick up` flag and displays all items.
- `Raw` ignores both the `pick up` and `discard` flags, and displays all items without converting anything to gold.

###### Adjusting the Value of Items
We have tried our best to make the value of items in Tibialyzer accurate. However, different items have different values on different worlds. Certain item values might not be accurate on your world. To fix this, you can manually adjust the value of items in the `item@` view. Simply click on the `up` arrows to increase the value of an item, and click on the `down` arrows to decrease it.


## Hunt Management
Tibialyzer records the loot you find in **Hunts**. A **Hunt** in Tibialyzer is an object that stores the loot you find. Hunts can be managed on the **Hunting** page of Tibialyzer.

Whenever you kill a creature, the loot is added to the **active hunt** (or **current hunt**). You can switch which hunt is active by selecting a different hunt and pressing the `Set As Active Hunt` button. Alternatively, you can use the `switch@[huntname]` command. 

However, hunts have additional options. For each hunt, you can specify a set of creatures that are relevant to the hunt in the **Creature List**. These creatures are called **tracked creatures**. When one of these specified creatures is killed, special events can happen depending on the settings of the hunt.

Setting | Description
------------ | -------------
`Display All Creatures` | If this setting is disabled, **only** the loot of the tracked creatures is displayed. 
`Activate if tracked creature is killed` | If any of the tracked creatures are killed, this hunt is set as the currently active hunt.
`Always add tracked creature to hunt` | If any of the tracked creatures are killed, the loot of the tracked creature is added to this hunt **in addition to** being added to the currently active hunt.

In addition to these settings relating to tracked creatures, hunts have the following settings/buttons.

Setting | Description
------------ | -------------
`Clear Hunt On Startup`|When Tibialyzer is started, all the loot is cleared from this hunt.
`Save Log To File`|Saves all the log messages of the hunt to a file. Log messages are messages in the form of `12:34 Loot of a deer: meat`.
`Load Log From File`|Clears the hunt, and replaces the current loot with log messages loaded from a file.
`Show All Loot`|`loot@[huntname]`
`Clear Log`|`reset@[huntname]`

## Personal Usage
My personal usage of hunts is as follows. I have one Main Hunt. This hunt holds the loot of the current hunt I am on. I `reset@` this hunt every time I go back to town to resupply. 

In addition to the Main Hunt, I have several hunts to keep track of total kills of certain creatures. I have, for example, a `Demons` hunt that has `Demon` as tracked creature and the setting `Add tracked creatures to this hunt, even if hunt is not active` enabled. Whenever I kill a `Demon`, it is added to the `Demons` hunt. Using this hunt, I can keep track of my total loot of all demons, and look at it through the command `loot@demons`.
