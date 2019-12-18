## Teleport to spawn when going back to the hub server
Use this plugin: https://www.spigotmc.org/resources/spawnx.46890/

## "Nothing to pass through" in chat or teleporting when clicking the item
Edit the WorldEdit config and set navigation wand item to -1. If you still get teleported, you may need to do `/tool none` while holding the compass item in your hand to unbind the tool from your item afterwards.

## Creating glass patterns
By default, the config contains an item with the slot set to -1. That means that it will fill every slot that is not occupied by another item. If you want to, for example, create a checkerboard pattern with white and black stained glass, set the -1 item to one of the two colors, and add glass panes for the other color manually.

Example for premium v2.0.0 on Minecraft 1.14:
```yml
rows: 1

menu:
-1:
  item: BLACK_STAINED_GLASS_PANE
1:
  item: WHITE_STAINED_GLASS_PANE
3:
  item: WHITE_STAINED_GLASS_PANE
5:
  item: WHITE_STAINED_GLASS_PANE
7:
  item: WHITE_STAINED_GLASS_PANE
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
1:
  action: none
  online:
    item: STAINED_GLASS_PANE
    data: 0
    name: ' '
3:
  action: none
  online:
    item: STAINED_GLASS_PANE
    data: 0
    name: ' '
5:
  action: none
  online:
    item: STAINED_GLASS_PANE
    data: 0
    name: ' '
7:
  action: none
  online:
    item: STAINED_GLASS_PANE
    data: 0
    name: ' '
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
* Premium: Are permissions enabled? If so, you'll need to give your players the proper permission.
* See [https://github.com/ServerSelectorX/ServerSelectorX/wiki/FAQ#item-is-not-added-to-the-players-inventory](https://github.com/ServerSelectorX/ServerSelectorX/wiki/FAQ#item-is-not-added-to-the-players-inventory)

## Items do nothing when clicked and can be dragged out of the inventory
* If you're using the free version, update to 3.3.0+
* Check that you do not have multiple menus with the same title
* Restart your server
* Remove all other plugins, and then add them back in one by one until the issue is back.

## The menu does not open
This is caused by a configuration error. You should probably contact support, since it can be hard to track down the issue yourself. A few tips:
* Make sure that you are using the correct version of ServerSelectorX for your Minecraft server version.
* If you see `Caused by: java.lang.IllegalArgumentException: No enum constant org.bukkit.Material.SOMETHING` you have entered an invalid item name. See [item names](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Item-names)
* Check for invalid indentation and missing online/offline sections. See [Menu items (premium)](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Menu-items-premium) and [Menu items (free)](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Free-%7C-Items-in-the-server-selector)
* If you are using a command to open the menu, remember that you need to fully restart the server (instead of using /ssx reload) after changing commands.
* You cannot set an item to AIR. If you are using Premium v2.0.0+, use `item: NONE` to hide the item.
* If you see `java.lang.ArrayIndexOutOfBoundsException` in the console, check that the number of rows of your menu is high enough to fit all items.
## After setting ping-server to true, the server is always offline
Make sure you have set up [server pinging](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Free-%7C-Server-Pinging) correctly

## SSL error in the free version
`
javax.net.ssl.SSLHandshakeException: sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
`
and/or
`
sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
`
You are using an old version of java. Update to the latest version of java 7 or 8. (At least java 7u111 or java 8u101). If you use shared hosting (control panel only) please forward this to your host.

## SSX Connector: Unexpected end of file from server
This error appears when:
* ServerSelectorX is still starting or has shut down during communication (you may see the error appear once or twice when stopping, starting, restarting or reloading the server)
* You accidentally entered the Minecraft port instead of the ServerSelectorX port in your SSX-Connector config file. ServerSelectorX runs on its own port!
* A Minecraft server is running on the port used by ServerSelectorX. Did you use a free port for ServerSelectorX? When using Pterodactyl Panel, make sure that the ServerSelectorX port is not set to primary in the allocations tab.

## Item is not added to the player's inventory
- Is giving the item on join enabled?
- Are you using the [correct item name](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Item-names)?
- If you're using Premium-2.0.0-rc3, Premium-2.0.0-rc3-legacy or Premium-rc4-legacy, `clear-inv` must be disabled in `global.yml` because of a bug.
- Another plugin might be clearing the player's inventory after ServerSelectorX has added the item. Some plugins do this depending on a permission, which is why sometimes only opped or non-opped players get the server selector. Disable the option for any plugins that do this. If it still doesn't work, remove all plugins one by one until it does. Keep in mind that plugins may have this behavior when they don't say they do, and even if it is disabled in the config (because of a bug).

If another plugin clears the player's inventory and you can't disable it, you can add a give delay (Premium v2+)
In the item config file:
```yaml
give:
  join: true
  delay: 1 # Delay giving the item 1 tick
```

# MOTD placeholder in the premium version displays the motd in server.properties, not the one from my plugin
Many plugins that claim to change the server more, don't actually don't this. They only modify the motd in the so called ServerListPingEvent, which is called when a player pings the server from the server list. It is not called by SSX-Connector, because it does not ping the server. You should probably be using an add-on specifically for your plugin: 
* Connector 1.3: https://github.com/ServerSelectorX/Connector-Addons
* Connector 2.0: https://github.com/ServerSelectorX/Connector-Addons/tree/v2
* If no addon for your plugin is listed here, please request it.

# Use special characters in item name / lore
Use the unicode escape sequence. First, look up the unicode ID for your character on [wikipedia](https://en.wikipedia.org/wiki/List_of_Unicode_characters). For example: `U+00B1` for `±`. Then, in the config use `\u00b1`. Make sure to use double quotes for strings where you use these characters! Example:
```yaml
lore:
  - "Some number: 30 \u00b1 5\u0025"
```
output:
```
Some number: 30 ± 5%
```