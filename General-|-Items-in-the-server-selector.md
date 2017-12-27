# Online/Offline/Dynamic
By default, the "online" section is always used. You can remove the other sections to clean up your config. 

If you want different items if your server is offline or depending on motd, you need to enable [server pinging](https://github.com/Derkades/ServerSelectorX/wiki/Server-Pinging).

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
Item: See (link) for a list of item names<br>
Data: Used for e.g wool/glass colors and tool durability<br>
Enchanted: Gives the item a glow. Does not work for all items currently.<br>
Name: Name of the item with color codes<br>
Lore: Text displayed as description of the item<br>

# Placeholders
You can use all PlaceholderAPI placeholders (assuming you have installed PlaceholderAPI and all required cloud addons). In addition, ServerSelectorX also adds a couple of placeholders:
## Free version
You can use the placeholders `{online}`, `{max}`, `{ping}` and `{motd}` in your lore (and item name?) if server pinging is enabled
## Premium version
You can use placeholders added by addons in your ServerSelectorX_Connector folder. See the premium installation instructions for more information.

