This page contains a list of more various commands that have not been mentioned at other places in the Wiki.

Command | Description
------------ | -------------
`close@` | Instantly closes all notifications (both rich and simple notifications).
`refresh@` | Opens the last notification that was opened. If a notification is still opened, refresh the timer so it does not expire.
`recent@` | Shows a list of all recently typed commands in the chat (also by other players).
`last@` | Executes the command that was last typed in the chat (also by other players).
`url@` | Shows a list of all URLs recently typed in the chat (also by other players).
`url@[playername]` | Opens the last url send by [playername] in the chat in your browser.
`char@[charname]` | Opens the character page of the specified Tibia character in your browser. For example, `char@Mytherin` opens [my character page](https://secure.tibia.com/community/?subtopic=characters&name=mytherin).
`wiki[search]` | Opens the `tibia.wikia.com` page for the specified search term in your browser. For example, `wiki@golden armor` opens [the golden armor page](http://tibia.wikia.com/wiki/Golden_Armor).
`clipboard@` | Copies a string describing the loot you have found to the clipboard.
`look@` | Shows a list of all items, creatures and NPCs you have looked at in the last 5 minutes.


## Database Commands
These commands are used by Tibialyzer internally, but can also be used by the player directly.

Command | Description
------------ | -------------
`pickup@[itemname]` | Set the pick-up flag of the item type `[itemname]` to true.
`nopickup@[itemname]` | Set the pick-up flag of the item type `[itemname]` to false.
`convert@[itemname]` | Set the pick-up flag of the item type `[itemname]` to true.
`noconvert@[itemname]` | Set the pick-up flag of the item type `[itemname]` to false.
`setval@[itemname]=[value]` | Set the value of `[itemname]` to `[value]`.
