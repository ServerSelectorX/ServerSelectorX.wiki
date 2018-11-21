Menu File Configuration

Integer:
```
option: 1
```
String:
```
option: value
option: 'value'
option: "value"
option: 'It''s a value.'
```
List:
```
option:
- value
- 'value'
- "value"
option: [value, 'value', "value"]
```
# 0 rows [integer: 1 to 9]
The number of rows the menu will have. It is recommended to use a number below 6 (double chest). You can use a number higher than 6, but the menu will look weird.

# 0 title [string: color]
The title of the server selector, displayed at the top of the GUI. You can use color codes here. You cannot have multiple menus with the same title. The title cannot be longer than 32 characters due to a minecraft limitation.

# 0 item [section]
## enabled [boolean]
Whether the menu should be opened when the item is clicked in the hotbar
## 2 title [string: color]
Name of the item
## 2 lore [list: color]
Lore of the item. If you don't want a lore, just remove this option.
## 2 material [string: material]
Item material (type), as listed in the Material enum.
## 2 data [integer: 0 to 15]
Data value of the item, for example for wool/glass/clay colors. For versions below 1.13.
## 2 on-join
### 4 enabled [boolean]
Whether the item should be added to the player's inventory when they join
### 4 slot [integer: -1 to 8]
The number of the slot the item should be placed in. The first slot is the number zero, the last slot is number eight. To put the item in the first available slot, set the slot to -1. If the hotbar has no available slots, the item will be put in the player's inventory. If the inventory is full it will be dropped on the ground at the player's feet.
## 2 right-click [boolean]
Whether the menu should be opened when the player right clicks the item.
## 2 left-click [boolean]
Whether the menu should be opened when the player left clicks the item.

# 0 commands
List of commands that open the menu when executed. You can add as many or as little commands as you want. If you don't want any commands, just remove this option. After changing this option you need to fully restart your server, just doing /ssx reload is not enough.

# 0 permission: [section]
## 2 use
Enable a permission for the using the menu (clicking on an item or running a command). The permission is `ssx.open.<menu name>`, for example `ssx.click.default`. 
## item
Enable a permission for receiving the item. Players who do not have this permission will not be given an item when they join. The permission is `ssx.item.<menu name>`

# 0 url-message [string]
The message sent in chat when a player clicks on an item with `action: 'url:https://example.com'`. Minecraft can only open links from chat, so the plugin sends a link in chat after clicking on an item.

# 0 open-on-join [boolean]
If enabled, the menu will be opened for all players that join the server. For obvious reasons, this should only be set to true for one menu.

# 0 menu [section]
## 2 <slot number> [section]
### 4 item-count [integer: 1 to 64]
Not in the config by default. How many items are in the slot. If you remove this option it will default to 1.
### 4 dynamic-item-count [boolean]
Not in the config by default. When set to true, the item count is set to the number of players on the server. When there are more than 64 players online, the item count is set to 1. When you set this option to true, you can remove `item-count`.
### 4 hide-flags [boolean]
Not in the config by default. Set to true to hide all item flags (e.g. "+2 Attack Damage", "Unbreaking II"). May result in an error on some versions.
### 4 item [string: material]
Item material (type), as listed in the Material enum
### 4 data [integer: 0 to 15]
Not in the config by default. Data value of the item, for example for wool/glass/clay colors. For versions below 
### 4 enchanted [boolean]
Make the item glow (without displaying an enchantment in the item lore)
### 4 name [string: color]
Name of the item
### 4 lore: [list: color]