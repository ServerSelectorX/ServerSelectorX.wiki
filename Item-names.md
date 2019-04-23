ServerSelectorX uses bukkit item names. You cannot use item IDs or minecraft item names.

You can find a list of bukkit item names here:
* 1.7.10: http://docs.codelanx.com/Bukkit/1.7.10/org/bukkit/Material.html
* 1.8: http://docs.codelanx.com/Bukkit/1.8/org/bukkit/Material.html
* For 1.8+ use the link for 1.8. For items that have been added since 1.8 and are missing from the, try to guess.

Some common mistakes are listed here: https://github.com/ServerSelectorX/ServerSelectorX/wiki/FAQ#items-not-working

You can find a list of data values (for colors) in #information. 

Note for 1.13: Even though item names have changed, you still have to use pre 1.13 item names if you are using 1.13. This is because the plugin was made for versions below 1.13 and spigot will automatically convert old item names to new item names. If you enter a 1.13 item name, it will try to convert it and fail.

## Common mistakes
* Clock - WATCH
* Crafting table - WORKBENCH
* Shovel - WOOD_SPADE
* Slab - STEP
* Snow - SNOW_BLOCK (SNOW is one layer)
* Leather armor doesn't use special names (leather tunic - LEATHER_CHESTPLATE)
* Mushroom blocks - HUGE_MUSHROOM_1 and HUGE_MUSHROOM_2
* Pressure plates - e.g. STONE_PLATE, IRON_PLATE
* Iron bars - IRON_FENCE