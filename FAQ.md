# It doesn't work!!11!
Copy paste the contents of /logs/latest.log to hastebin and send me the link, along with your (paper/taco)spigot version. Please also tell me what did not work. An option in the config? Opening the server selector? Does the plugin not load at all?

# My item is stone
Use the correct item name as listed [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).
Common mistakes:
* Clock - WATCH
* Crafting table - WORKBENCH
* Wooden shovel - WOOD_SPADE
* Slab - STEP
* Snow - SNOW_BLOCK (SNOW is one layer)
* Leather armor doesn't use special names (leather tunic - LEATHER_CHESTPLATE)
* Mushroom blocks - HUGE_MUSHROOM_1 and HUGE_MUSHROOM_2
* Pressure plates - e.g. STONE_PLATE, IRON_PLATE

# How do I create submenus?
Create a new server selector, set item and command to none.

# How do I create a new server selector?
Create a new menu in the menu folder by copying default-selector.yml. In this example I'll be calling it "skywars.yml". Your directory tree should look something like this:
```
ServerSelectorX
├── menu/
│   ├── default.yml
│   └── skywars.yml
└── config.yml
```

Edit skywars.yml and add your skywars servers in there

Add an item to your main menu, and configure it to open the skywars selector:
```
action: 'sel:skywars'
```
