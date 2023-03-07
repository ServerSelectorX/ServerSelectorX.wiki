Click on the link for your Minecraft and ServerSelectorX version for a list of item names. Make sure to enter them in the config fully capitalized.

| ServerSelectorX version | Minecraft version | Link |
| - | - | - |
| legacy | 1.7.10 | https://helpch.at/docs/1.7.10/org/bukkit/Material.html
| legacy | 1.8 | https://helpch.at/docs/1.8/org/bukkit/Material.html
| legacy | 1.9 | https://helpch.at/docs/1.9/org/bukkit/Material.html
| legacy | 1.10 | https://helpch.at/docs/1.10/org/bukkit/Material.html
| legacy | 1.11 | https://helpch.at/docs/1.11/org/bukkit/Material.html
| legacy | 1.12 | https://helpch.at/docs/1.12/org/bukkit/Material.html
| non-legacy | 1.13 | https://helpch.at/docs/1.13/org/bukkit/Material.html
| non-legacy | 1.14 | https://helpch.at/docs/1.14/org/bukkit/Material.html
| non-legacy | 1.15 | https://helpch.at/docs/1.15/org/bukkit/Material.html
| non-legacy | 1.16 | https://helpch.at/docs/1.16.4/org/bukkit/Material.html
| non-legacy | 1.17 | https://helpch.at/docs/1.17.1/org/bukkit/Material.html
| non-legacy | 1.18 | https://helpch.at/docs/1.18/org/bukkit/Material.html
| non-legacy | 1.19 | https://helpch.at/docs/1.19/org/bukkit/Material.html
| non-legacy | latest | https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html

Weird names in legacy versions:
* Clock `WATCH`
* Crafting table `WORKBENCH`
* Gunpowder `SULPHUR`
* All dyes `INK_SACK` with data values
* Shovels `*_SPADE`
* Minecart TNT `EXPLOSIVE_MINECART`
* Mushroom blocks `HUGE_MUSHROOM_1` and `HUGE_MUSHROOM_2`
* Wood logs `LOG` (oak, birch, spruce, jungle) and `LOG_2` (acacia, dark oak) with data values, see below

## Player heads
Go [here](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Player-heads)

## Colors in <1.13
To use colored items in legacy versions,  use data values. For example, for blue stained glass panes do
```yaml
item: STAINED_GLASS_PANE
data: 11
```
You can find these data values in-game in the creative menu with advanced tooltips enabled (`F3`+`H`).