# Online/Offline
By default, the `offline` section is always used. If you enable server pinging , the `online` section is used when the server is online, and the `offline` section is used when the server is offline.

# Item options
```yaml
item: BED
data: 0
name: '&aBedwars Server'
lore:
  - Bedwars
```
* item: The item name: [1.7.10](https://helpch.at/docs/1.7.10/org/bukkit/Material.html) [1.8](https://helpch.at/docs/1.8/org/bukkit/Material.html) [1.9](https://helpch.at/docs/1.9/org/bukkit/Material.html) [1.10](https://helpch.at/docs/1.10/org/bukkit/Material.html) [1.11](https://helpch.at/docs/1.11/org/bukkit/Material.html) [1.12](https://helpch.at/docs/1.12/org/bukkit/Material.html) [1.13](https://helpch.at/docs/1.13/org/bukkit/Material.html) [1.14](https://helpch.at/docs/1.14/org/bukkit/Material.html) [1.15](https://helpch.at/docs/1.15/org/bukkit/Material.html) [1.16](https://helpch.at/docs/1.16.4/org/bukkit/Material.html) [1.17](https://helpch.at/docs/1.17.1/org/bukkit/Material.html) [1.18](https://helpch.at/docs/1.18/org/bukkit/Material.html) [1.19](https://helpch.at/docs/1.19/org/bukkit/Material.html) [latest](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)
* data: Item data value for <1.13
* name: Name of the item with color codes
* lore: Text displayed as description of the item
* enchanted (optional): set to true to add an enchantment to the item (v3.7.0+)
* model-data (optional) set to a number to add CustomModelData to the item (v3.8.0+)

# Placeholders
You can use all PlaceholderAPI placeholders (assuming you have installed PlaceholderAPI and all required cloud addons). In addition, ServerSelectorX also adds a couple of placeholders: You can use the placeholders `{online}`, `{max}` and `{motd}` in your lore and item name if server pinging is enabled
