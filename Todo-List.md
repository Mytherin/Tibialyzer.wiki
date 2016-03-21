On this page is my Todo List for Tibialyzer, shared here so other people can see what I'm planning to do (or potentially help me do them).

## Easy
- Add option to select 'default' creature view to display when you look at a creature (stats@ or creature@)
- Add option to select on which monitor notifications pop up, either Tibia's monitor or Tibialyzer's monitor (for people with multi-monitor setups)
- Add total waste counter to summary@
- Modify damage % to be based off of DPS instead of Total Damage
- Add toggle setting to ignore any scanned duplicate messages
- Add route button to map@

## Medium
- Change memory reading of C client to the work done by Tone (see #3) **[In Progress by Mytherin]**
- Add the HUD from villor to Tibialyzer (See #16)
- Create notification that displays player stats' (level, experience, magic level, skills with progress bars)
- Save item waste per hunt to the loot database so it is persistent
- Customizable sound effect on loot notification
- Smarter import log parsing: also parse Total Time Hunted based on the time of messages
- Track achievements -> Display notification on achievement, add option to automatically copy achievement text to clipboard. Possibly add achievement icons for certain achievements (like Mount Icons for Mount achievements).
- For char@ command, show information in a compact notification instead of loading a website.
- Track damage dealt to each monster type, and allow filtering in damage@ based on the monsters in question (e.g. only show damage done to Behemoths, or show damage to boss).
- Backpack screenshot: Export loot in the form of a 'backpack screenshot' that many Tibia loot pictures use; i.e. many backpacks filled with items. 

###### Database Stuff
- Add location of different Bosses to Tibialyzer in some new table in the database, and add Route button to boss display
- Add missing teleporters/doors to Pathfinding database
- Fix issue with water being considered unwalkable when it is (in Quara/Deepling areas)
- In tibia.wikia.com scan script: make it so redirects work properly
- Fix quest rewards scanning to include a count of each item
- Remove HuntDirections
- Add achievements to database (scan achievement list: http://tibia.wikia.com/wiki/Achievements)
- Rework QuestDirections to work based off of the new route@ pathfinding and make quest direction box look better

## Hard
- Port the Outfiter from tibia.wikia.com to Tibialyzer
- Port to Linux using Monodevelop

## Unknown
- Fix Load Log From File (doesn't work anymore)
