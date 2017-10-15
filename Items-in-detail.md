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
Item: See <link> for a list of item names<br>
Data: Used for e.g wool/glass colors and tool durability<br>
Enchanted: Gives the item a glow. Does not work for all items currently.<br>
Name: Name of the item with color codes<br>
Lore: Text displayed as description of the item<br>

# Placeholders
Placeholders work in the item name and lore.
{online} - You can use this placeholder for all items that teleport the player to a server.

{max} {ping} {motd} - You can use these placeholders if server pinging is enabled.

You can also use any PlaceholderAPI placeholders.