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
Please check your console for errors. A few common errors are listed below. The important lines are highlighted with an arrow (`<----`).
```
[11:37:51 WARN]: [ServerSelectorX] Task #1511 for ServerSelectorX v3.2.4 generated an exception
java.lang.ArrayIndexOutOfBoundsException: 11
```
This means that you are probably using a slot that is outside of your menu. For example, this might happen when you put an item in slot 12 while your menu only has 1 row. Set `rows` to a higher number (max 6) at the top of your config
***
```
09.02 19:25:36 [Server] WARN [ServerSelectorX] Plugin ServerSelectorX v3.2.4 generated an exception while executing task 873
09.02 19:25:36 [Server] INFO java.lang.NullPointerException: null
09.02 19:25:36 [Server] INFO at xyz.derkades.derkutils.bukkit.ItemBuilder.name(ItemBuilder.java:66) ~[?:?] <----
09.02 19:25:36 [Server] INFO at xyz.derkades.serverselectorx.SelectorMenu$1.run(SelectorMenu.java:207) ~[?:?]
09.02 19:25:36 [Server] INFO at org.bukkit.craftbukkit.v1_12_R1.scheduler.CraftTask.run(CraftTask.java:71) ~[spigot1122.jar:git-Spigot-3d850ec-809c399]
```
This usually occurs when using the item "AIR". You cannot use the item "AIR" in the menu. To remove an item, remove the whole section of the item (starting with the slot number)
***
```
[12:16:56] [Craft Scheduler Thread - 3633/WARN]: [ServerSelectorX] Plugin ServerSelectorX v3.2.4 generated an exception while executing task 2690525
java.lang.IllegalArgumentException: No enum constant org.bukkit.Material.SOMETHING <----
    at java.lang.Enum.valueOf(Enum.java:238) ~[?:1.8.0_111]
    at org.bukkit.Material.valueOf(Material.java:1) ~[spigot.jar:git-Spigot-5695bca-53fccdf]
    at xyz.derkades.serverselectorx.SelectorMenu$1.run(SelectorMenu.java:200) ~[?:?]
    at org.bukkit.craftbukkit.v1_12_R1.scheduler.CraftTask.run(CraftTask.java:71) ~[spigot.jar:git-Spigot-5695bca-53fccdf]
    at org.bukkit.craftbukkit.v1_12_R1.scheduler.CraftAsyncTask.run(CraftAsyncTask.java:52) [spigot.jar:git-Spigot-5695bca
```
You are using an invalid item name. Please see the [items not working](https://github.com/ServerSelectorX/ServerSelectorX/wiki/FAQ#items-not-working) section of the FAQ for more info.

## Placeholders are not working
In order to use placeholders you have to set up [server pinging](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Free-%7C-Server-Pinging)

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