This page contains a list of common issues you might have with Tibialyzer.

## Tibialyzer does not start, or Tibialyzer does not work properly even though it has started.

Try launching Tibialyzer as administrator. While on most machines this is not necessary, it seems to fix some permission issues that prevent Tibialyzer from working.

Also note that location in which you have placed your Tibialyzer client. If you have placed the Tibialyzer client in a location such as `Program Files` it needs administrator rights to access its own database. It is recommended that you place Tibialyzer in a location where it does not need administrator rights, such as your `Desktop`, `Users` or `Documents` folder.

## Tibialyzer launches and scans the memory, but certain parts of it do not work (such as the damage meter)

Note that Tibialyzer only works properly if you have all server log messages enabled. If you have certain types of server log messages disabled, certain aspects of Tibialyzer do not work. Check out the [Quick Start Guide](https://github.com/Mytherin/Tibialyzer/wiki/Quick-Start-Guide) for information on how to enable these server log messages.

## When I copy a loot message it duplicates it in Tibialyzer.

This is a known issue, please refrain from copying loot drops from the server log. If you do accidently copy an item from the server log, you can delete the duplicate log messages by heading to the **Logs** tab, selecting the duplicate log messages and hitting the **Delete** key on your keyboard.

## When I `look` at a stack of certain items Tibialyzer does not open the item window, but it does work if I look at a single item.

When you look at a stack of items, Tibia displays the plural form of this item. For example, `small ruby` becomes `small rubies`. Tibialyzer can handle items that have a simple plural form where only the letter `s` is added to the end of the item, such as the plural form of gold: `gold coin` → `gold coins`. However, when an item has an irregular plural form, Tibialyzer needs to be informed of this specific special plural form. This happens with plural forms such as `small ruby`→`small rubies`. I have added a number of these already, but I am likely missing a few. If you have this issue with any items, please send a message to [my reddit account here](https://www.reddit.com/user/BadgerBadger8264/) stating the name of this item.


