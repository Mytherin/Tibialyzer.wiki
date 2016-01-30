<img align="right" src="https://raw.githubusercontent.com/Mytherin/Tibialyzer/master/Images/demonstats.png" alt="demon loot">

Tibialyzer contains a vast amount of information about the Tibia world, which it can conveniently display to you while you are playing Tibia. In this guide, a set of commands is given for each of the types of objects that are present in the Tibia world. 

If you perform a command that requires the name of an object in Tibia, such as `creature@[creaturename]`, and the creature with that name does not exist, Tibialyzer will search all creatures for creatures that have [creaturename] in their name. 

For example, the command `creature@lizard`, will return a list with all creatures with `Lizard` in their name. The command `creature@` will return a list of all creatures.

###### Creatures
Command | Description
------------ | -------------
`creature@[creaturename]` | Displays the loot drops of `[creaturename]`
`stats@[creaturename]` | Displays the stats of `[creaturename]`

###### Items
Command | Description
------------ | -------------
`item@[itemname]` | Displays information about `[itemname]`
`[cityname]@[itemname]` | Searches for a NPC that buys or sells `[itemname]` in city `[cityname]`. For example, if you want to find which NPC sells mana potions in Darashia, you can use the command `darashia@mana potion`
`category@[categoryname]` | Displays a list of all items that belong to the category `[categoryname]`, e.g. `category@rods`

###### NPCs
Command | Description
------------ | -------------
`npc@[npcname]` | Displays information about `[npcname]`
`npc@[cityname]` | Displays a list of all NPCs in `[cityname]`


###### Hunts
Command | Description
------------ | -------------
`hunt@[huntname]` | Displays information about `[huntname]`
`hunt@[level]` | Displays hunts that are close to level `[level]`
`hunt@[min]-[max]` | Displays hunts with level between `[min]` and `[max]`
`hunt@[cityname]` | Displays hunts in the city `[cityname]`
`hunt@[creaturename]` | Displays hunts that contain the creature `[creaturename]`


###### Spells
Command | Description
------------ | -------------
`spell@[spellname]` | Displays information about `[spellname]`
`spell@[vocation]` | Displays all spells for `[vocation]`
`[cityname]@[spellname]` | Displays a NPC that teaches `[spellname]` in `[cityname]`

###### Quest
Command | Description
------------ | -------------
`quest@[questname]` | Displays information about `[questname]`
`quest@[cityname]` | Displays all quests in `[cityname]`

###### Outfit
Command | Description
------------ | -------------
`outfit@[outfitname]` | Displays information about `[outfitname]`

###### Mounts
Command | Description
------------ | -------------
`mount@[mountname]` | Displays information about `[mountname]`

