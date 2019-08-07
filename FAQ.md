## Issues
See [Common issues](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Common-issues)

## Teleport to spawn when going back to the hub server
Use this plugin: https://www.spigotmc.org/resources/spawnx.46890/

## Creating glass patterns
By default, the config contains an item with the slot set to -1. That means that it will fill every slot that is not occupied by another item. If you want to, for example, create a checkerboard pattern with white and black stained glass, set the -1 item to one of the two colors, and add glass panes for the other color manually.

Example for premium v2.0.0 on Minecraft 1.14:
```yml
rows: 1

menu:
-1:
  item: BLACK_STAINED_GLASS_PANE
  name: ' '
1:
  item: WHITE_STAINED_GLASS_PANE
  name: ' '
3:
  item: WHITE_STAINED_GLASS_PANE
  name: ' '
5:
  item: WHITE_STAINED_GLASS_PANE
  name: ' '
7:
  item: WHITE_STAINED_GLASS_PANE
  name: ' '
```
Example for free 3.3.1 on Minecraft 1.8.8
```yml
rows: 1

menu:
-1:
  action: none
  online:
    item: STAINED_GLASS_PANE
    data: 15
    name: ' '
    lore: []
1:
  action: none
  online:
    item: STAINED_GLASS_PANE
    data: 0
    name: ' '
    lore: []
3:
  action: none
  online:
    item: STAINED_GLASS_PANE
    data: 0
    name: ' '
    lore: []
5:
  action: none
  online:
    item: STAINED_GLASS_PANE
    data: 0
    name: ' '
    lore: []
7:
  action: none
  online:
    item: STAINED_GLASS_PANE
    data: 0
    name: ' '
    lore: []
```
## Add a new item
Copy an existing item. An item looks like this:
```yml
3:
  online:
    ...
  offline:
    ...
```
`3` is the slot number. If you want to add another item in slot 5, copy it and change the slot number to 5:
```yml
3:
  online:
    ...
  offline:
    ...
5:
  online:
    ...
  offline:
    ...
```
## Only opped players get the server selector
* Premium only: Are permissions enabled? If so, you'll need to give your players the proper permission.
* Premium only: Is `clear-inv` turned on, and are you using a version older than 2.0.0-rc4 or 2.0.0-rc4.1-legacy? There is a bug with this feature that it clears the players inventory after giving the server selector. Opped players have the bypass permission and keep their items. Disable `clear-inv` for now.
* Remove all other plugins and try again. Some plugins clear the player's inventory on join. The inventory might not be cleared for opped players if the plugin has a bypass permission.