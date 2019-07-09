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
* item: The [name of this item](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Item-names).
* data: Used for e.g wool/glass colors and tool durability. Not present in versions 3.4.0+
* enchanted: Gives the item a glow. Does not work for all items currently.
* name: Name of the item with color codes
* lore: Text displayed as description of the item

# Placeholders
You can use all PlaceholderAPI placeholders (assuming you have installed PlaceholderAPI and all required cloud addons). In addition, ServerSelectorX also adds a couple of placeholders: You can use the placeholders `{online}`, `{max}`, `{ping}` and `{motd}` in your lore (and item name?) if server pinging is enabled
