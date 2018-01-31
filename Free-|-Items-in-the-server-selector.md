# Online/Offline
By default, the `online` section is always used. If you set up [server pinging](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Free-%7C-Server-Pinging), the `online` section is used when the server is online, and the `offline` section is used when the server is offline.

[You can also change the item depending on motd](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Free-%7C-Dynamic-items)

# Item basics
```
item: DIAMOND_SWORD
data: 0
enchanted: true
name: '&aKitPvP Server'
lore:
  - Lorem ipsum
  - Dolor sit amet
```
Item: The name of this item. [Menu stops opening after changing the item name?](https://github.com/ServerSelectorX/ServerSelectorX/wiki/FAQ#items-not-working)<br>
Data: Used for e.g wool/glass colors and tool durability<br>
Enchanted: Gives the item a glow. Does not work for all items currently.<br>
Name: Name of the item with color codes<br>
Lore: Text displayed as description of the item<br>

# Placeholders
You can use all PlaceholderAPI placeholders (assuming you have installed PlaceholderAPI and all required cloud addons). In addition, ServerSelectorX also adds a couple of placeholders: You can use the placeholders `{online}`, `{max}`, `{ping}` and `{motd}` in your lore (and item name?) if server pinging is enabled
