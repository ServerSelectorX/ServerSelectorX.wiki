## Quick links (not all questions)
[My menu is not opening](https://github.com/ServerSelectorX/ServerSelectorX/wiki/FAQ#my-menu-is-no-longer-opening-after-making-config-changes)
<br>[Placeholders are not working](https://github.com/ServerSelectorX/ServerSelectorX/wiki/FAQ#placeholders-are-not-working)
<br>[My server is always offline](https://github.com/ServerSelectorX/ServerSelectorX/wiki/FAQ#my-server-is-always-offline)
<br>[How do I create submenus?](https://github.com/ServerSelectorX/ServerSelectorX/wiki/FAQ#how-do-i-create-submenus)
<br>[How do I create a second server selector?](https://github.com/ServerSelectorX/ServerSelectorX/wiki/FAQ#how-do-i-create-a-new-server-selector)

***
***

## It doesn't work!!11!
Copy paste the contents of `/logs/latest.log`, `/plugins/ServerSelectorX/config.yml` and relevant files in `/plugins/ServerSelectorX/menu` to hastebin and send me the link, along with your (paper/taco)spigot version. Please also tell me what did not work. An option in the config? Opening the server selector? Does the plugin not load at all?

Example:
Using PaperSpigot 1.8.8. My players don't get the server selector when they join.<br>
Log: https://hastebin.com/something<br>
Config: https://hastebin.com/something<br>
Menu file: https://hastebin.com/something

## My menu is no longer opening after making config changes
Please check your console for errors. Some common errors are listed [here](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Common-errors)

## My server is always offline
Make sure you have set up [server pinging](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Free-%7C-Server-Pinging) correctly. The [troubleshooting steps](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Free-%7C-Server-Pinging#troubleshooting) at the bottom of the wiki page may help.

## Items not working
Use the correct item name as listed here:
* [Item list for 1.12.2](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).
* [Item list for 1.8](http://docs.codelanx.com/Bukkit/1.8/org/bukkit/Material.html)

Do not add the `minecraft:` prefix found in vanilla. Also make sure to add data values in the data option below, instead of with a colon (wrong: `STONE:5`).
Common mistakes:
* Clock - WATCH
* Crafting table - WORKBENCH
* Shovel - WOOD_SPADE
* Slab - STEP
* Snow - SNOW_BLOCK (SNOW is one layer)
* Leather armor doesn't use special names (leather tunic - LEATHER_CHESTPLATE)
* Mushroom blocks - HUGE_MUSHROOM_1 and HUGE_MUSHROOM_2
* Pressure plates - e.g. STONE_PLATE, IRON_PLATE
* Iron bars - IRON_FENCE
<br>
You cannot use IDs and I will never add support for IDs. They have been deprecated for many years now, and will soon be removed entirely.

## How do I create submenus?
First create a new server selector as described below. Then, set the item to `NONE` and the command to `none`.

Add an item to your main menu, and configure it to open the other selector, for example a submenu for skywars:
```
action: 'sel:skywars'
```

## How do I create a new server selector?
Create a new menu in the menu folder by copying default-selector.yml. In this example I'll be calling it "skywars.yml". Your directory tree should look something like this:
```
ServerSelectorX
├── menu/
│   ├── default.yml
│   └── skywars.yml
└── config.yml
```

Make sure to change the title, item and command of this new server selector to avoid conflicts with the existing server selector(s).

## My servers say offline after I updated to 3.2.x, it did work in the previous version.
Are you using localhost or an internal ip? That will no longer work in the new version by default. This is because I now use an external website to ping servers because the old pinging code had a lot of problems which I did not know how to fix. You can either
1. Go to config.yml and set external-query to false to return to old behaviour
2. Open up your server to the internet and use the new and improved API. Make sure to also properly restrict your server so players can't join the server. A plugin called IP Whitelist will do this for you. Allow api.minetools.eu to access your server.
3. Buy the [premium version](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Premium) which does not use an external website for getting server info.