** Only use for v2 release candidate versions! For example Premium-v2.0.0-rc4 **

Data types:
* Integer:
```
option: 1
```
* String:
```
option: value
option: 'value'
option: "value"
option: 'It''s a value.'
option: "It's a value"
```
* List:
```
option:
- value
- 'value'
- "value"
option: [value, 'value', "value"]
```
# rows [integer: 1 to 9]
The number of rows the menu will have. It is recommended to use a number below 6 (double chest). You can use a number higher than 6, but the menu will look weird.

# title [string: color]
The title of the server selector, displayed at the top of the GUI. You can use color codes here. You cannot have multiple menus with the same title. The title cannot be longer than 32 characters due to a minecraft limitation.

# item [section]
## enabled [boolean]
Whether the menu should be opened when the item is clicked in the hotbar
## title [string: color]
Name of the item
## lore [list: color]
Lore of the item. If you don't want a lore, put 'none' in the first line.
## material [string: material]
Item material (type), as listed in the Material enum.
## data [integer: 0 to 15]
Data value of the item, for example for wool/glass/clay colors. For versions below 1.13.
## on-join
### enabled [boolean]
Whether the item should be added to the player's inventory when they join
### slot [integer: -1 to 8]
The number of the slot the item should be placed in. The first slot is the number zero, the last slot is number eight. To put the item in the first available slot, set the slot to -1. If the hotbar has no available slots, the item will be put in the player's inventory. If the inventory is full it will be dropped on the ground at the player's feet.
## right-click [boolean]
Whether the menu should be opened when the player right clicks the item.
## left-click [boolean]
Whether the menu should be opened when the player left clicks the item.

# commands
List of commands that open the menu when executed. You can add as many or as little commands as you want. If you don't want any commands, just remove this option. After changing this option you need to fully restart your server, just doing /ssx reload is not enough.

# permission [section]
## use [boolean]
Enable or disable a permission for opening the menu. The permission is `ssx.open.<menu name>`, for example `ssx.open.default`.
## message [string]
A message to send when the player does not have permission to open the menu. Remove the option to disable.
## item [boolean]
When set to true, require the permission `ssx.item.<menu name>` for receiving the item on join
## debug [boolean]
When set to true, the plugin will send log messages when players don't receive the menu on join because they don't have permission. This option can be used for figuring out why players don't get the server selector when you want them to.

# url-message [string]
The message sent in chat when a player clicks on an item with `action: 'url:https://example.com'`. Minecraft can only open links from chat, so the plugin sends a link in chat after clicking on an item.

# open-on-join [boolean]
If enabled, the menu will be opened for all players that join the server. For obvious reasons, this should only be set to true for one menu.

# menu [section]
See [Menu items (premium)](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Menu-items-premium)