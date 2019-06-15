# SSX Connector: Unexpected end of file from server
This error appears when:
* ServerSelectorX is still starting or has shut down during communication (you may see the error appear once or twice when stopping, starting, restarting or reloading the server)
* You accidentally entered the Minecraft port instead of the ServerSelectorX port in your SSX-Connector config file. ServerSelectorX runs on its own port!
* A Minecraft server is running on the port used by ServerSelectorX. Did you use a free port for ServerSelectorX? When using Pterodactyl Panel, make sure that the ServerSelectorX port is not set to primary in the allocations tab.

# Teleport to spawn when going back to the hub server
Use this plugin: https://www.spigotmc.org/resources/spawnx.46890/

# My menu does not open
Make sure that you
1. Are using the correct version of ServerSelectorX for your Minecraft server version
1. Are using correct [item names](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Item-names) 
1. Have not misplaced or left out options, check the wiki page for [free](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Free-%7C-Items-in-the-server-selector) or [premium](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Menu-items-premium).

# Creating glass patterns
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
# Add a new item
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
