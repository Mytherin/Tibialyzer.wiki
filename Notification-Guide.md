Tibialyzer can notify you when certain events happen in the game, to ensure that you do not miss anything important. 

<img align="right" src="https://raw.githubusercontent.com/Mytherin/Tibialyzer/master/Images/demonnotification.png" alt="demon notification">

## Loot Notifications
Tibialyzer keeps track of all the loot that you find. Tibialyzer can notify you when interesting items drop. It does this through the use of **Simple Notifications**. These notifications appear (by default) in the bottom-right corner, and give you a brief update on a situation.

In the **Settings** menu, you can customize when Tibialyzer notifies you of the items that are dropped by a creature. 

#### Always Show Loot Notification
If you enable this setting, a loot notification is shown for every creature you kill, regardless of what the creature drops. This is only recommended if you kill a low amount of creatures, such as when you are hunting Demons. 

#### Notification Value
If you enable the setting `Show Notifications on Items Worth More Than`, loot notifications are shown whenever an item drops that is worth more than the amount of gold specified in the textbox.

By default, this value is `2000`. This means that you are notified when items such as a `Knight Armor (5000)` drop.

#### Notification Ratio
If you enable the setting `Show Notifications for Items with Gold/Cap Ratio`, loot notifications are shown whenever an item drops that has a **gold/cap ratio** higher than the value specified in the textbox.

**Note:** If you have both `Notification Value` and `Notification Ratio` enabled, notifications will only be shown when **both** conditions are true. So if you have **Notification Value = 100** and **Notification Ratio = 10**, a notification will not be shown when a Plate Armor drops, as that has a **gold/cap ratio** lower than 10.

#### Notification on Specific Items
You can also specify individual items to be notified of. This is useful if you want to be notified of items that are easy to miss, such as `Honeycombs` when you are walking through Tiquanda, or `White Pieces of Cloth` when you are walking through Drefia.

Fill in the items you want to be notified of when they drop, one item per line. 

<img align="right" src="https://raw.githubusercontent.com/Mytherin/Tibialyzer/master/Images/eventnotification.png" alt="event notification">
## Event Notifications
In addition to being notified when loot drops, Tibialyzer can notify you when certain events happen. You can enable or disable this with the setting `Enable Notification On Event`.