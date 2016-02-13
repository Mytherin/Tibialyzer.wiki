Tibialyzer can show a popup to you when certain events happen in the game, to ensure that you do not miss anything important. 

<img align="right" src="https://raw.githubusercontent.com/Mytherin/Tibialyzer/master/Images/demonnotification.png" alt="demon notification">

## Loot Popups
Tibialyzer keeps track of all the loot that you find. Tibialyzer can notify you when interesting items drop. It does this through the use of **Popups**. These popups appear (by default) in the bottom-right corner, and give you a brief update on a situation.

In the **Popups** menu, you can customize when Tibialyzer notifies you of the items that are dropped by a creature. 

![Popup Menu](https://raw.githubusercontent.com/Mytherin/Tibialyzer/master/Images/popupmenu.png)

#### Item Value Popup
Through this setting, you can set a value threshold for popups. Whenever an item drops that is worth more than the specified value, you will be notified. After changing the value in the textbox, remember to click on the `Set Item Value Popup` button to update the popup conditions.

#### Gold/Cap Ratio Popup
Through this setting, you can have a popup when an item drops with a `gold/cap ratio` higher than the specified amount. A list of example gold/cap ratios can be found in the **Database** tab. After changing the value in the textbox, remember to click on the `Set Gold/Cap Ratio Popup` button to update the popup conditions.

#### Popup Items
You can also specify individual items to be notified of. This is useful if you want to be notified of items that are easy to miss, such as `Honeycombs` when you are walking through Tiquanda, or `White Pieces of Cloth` when you are walking through Drefia.

In the **Popup Conditions** box, fill in the items you want to be notified of. If the item is recognized, the item name will turn white. 

#### Popup Conditions
In the popup conditions box, you can specify custom conditions on which the notifications should trigger. They are written in the SQL language, and are part of the following query.

```sql
SELECT {0} FROM item,creature
```

The tables `item` and `creature` are set up as follows.
###### Item
name | value | capacity | count 
------------ | ------------- | ------------- | -------------
Name of the item. | Value of the item. | Capacity. | Amount of items dropped.

###### Creature

name | exp | hp
------------ | ------------- | ------------- 
Name of the creature. | Experience of the creature. | Life of the creature

#### Example Popup Conditions
Here are a bunch of example popup conditions, with an explanation of when they trigger.

###### Popup when the total loot of a creature exceeds 500
```sql
SUM(item.value * item.count) >= 500
```
###### Popup when a creature that gives more than 4000 experience is killed
```sql
creature.exp >= 4000
```
###### Popup when a creature drops more than four items
```sql
COUNT(*) >= 4
```

###### Always show a popup
```sql
1=1
```

###### Show a popup when an item drops with a gold/cap ratio above 100, that is worth at least 200 gold
```sql
item.value >= 200 AND (item.value / item.capacity) >= 100
```
#### Testing Popup Conditions
You can easily test whether or not a popup is displayed on a specific loot message. Paste the loot message in the box `Test Popup Message`, and click on the `Popup Test` button. If a popup shows up, the Popup Conditions or Popup Items trigger a popup on this loot message. Otherwise, the conditions determine that no popup should be displayed.

<img align="right" src="https://raw.githubusercontent.com/Mytherin/Tibialyzer/master/Images/eventnotification.png" alt="event notification">
## Event Notifications
In addition to being notified when loot drops, Tibialyzer can notify you when certain events happen. You can enable or disable this with the setting `Popup On Event` in the **Settings** tab.