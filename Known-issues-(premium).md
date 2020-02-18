There may be issues that are not (yet) listed here, especially just after a version has been released. If you find a bug, please contact me instead of/before adding it to this wiki page. It can be an issue with your configuration or server.

# 2.1.0 (in development)

# 2.1.0-legacy (in development)
* Heads cannot be enchanted.
* When opening a menu with an item, the item use animation plays every second while the menu is open (the compass in the corner of the screen moves up and down). To work around this issue, set `disable-updates: true` in the menu file.

# 2.0.2

# 2.0.2-legacy
* Heads cannot be enchanted.
* When opening a menu with an item, the item use animation plays every second while the menu is open (the compass in the corner of the screen moves up and down). To work around this issue, set `disable-updates: true` in the menu file.
* Config sync deletes all directories, even when deletion is disabled.

# 2.0.1
* Color codes don't work in cooldown message.
* Config sync deletes all directories, even when deletion is disabled.

# 2.0.1-legacy
* Heads cannot be enchanted
* When opening a menu with an item, the item use animation plays every second while the menu is open (the compass in the corner of the screen moves up and down). To work around this issue, set `disable-updates: true` in the menu file.
* Head using playername or head:auto doesn't work (custom texture heads do work)
* Color codes don't work in cooldown message.
* Config sync deletes all directories, even when deletion is disabled.

# 2.0.0
* Menu file has the wrong name. Rename `default.yml to `serverselector.yml` and in the command config change `openmenu:default` to `openmenu:serverselector`
* Color codes don't work in cooldown message.
* Config sync deletes all directories, even when deletion is disabled.

# 2.0.0-legacy
* Heads cannot be enchanted
* When opening a menu with an item, the item use animation plays every second while the menu is open (the compass in the corner of the screen moves up and down). To work around this issue, set `disable-updates: true` in the menu file.
* Menu file has the wrong name. Rename `default.yml to `serverselector.yml` and in the command config change `openmenu:default` to `openmenu:serverselector`
* Head using playername or head:auto doesn't work (custom texture heads do work)
* Color codes don't work in cooldown message.
* Config sync deletes all directories, even when deletion is disabled.

# 2.0.0-rc4
* You can't use player heads with custom player names (head:Derkades won't work, but head:auto will)
* Dynamic sections are broken
* Players can take items out of the menu in some cases

# 2.0.0-rc4-legacy
* The `open-on-join` option can't be used. If set to a menu, the player may be kicked on join and other plugins that make use of menus may stop working. 
* `clear-inv` doesn't work
* dynamic sections are broken
* enchanted items may not work (unconfirmed bug)
* Right clicking with the item on a block may break the menu (unconfirmed bug)
* Players can take items out of the menu in some cases

# 2.0.0-rc3
* You can't use player heads with custom player names (head:Derkades won't work, but head:auto will)
* The `open-on-join` option can't be used. If set to a menu, the player may be kicked on join and other plugins that make use of menus may stop working.
* Players can take items out of the menu in some cases

# 2.0.0-rc3-legacy
* The `open-on-join` option can't be used. If set to a menu, the player may be kicked on join and other plugins that make use of menus may stop working. 
* `clear-inv` doesn't work
* Players can take items out of the menu in some cases

# 2.0.0-rc2
* `enchanted` only works on some client and/or server versions
* The `open-on-join` option can't be used. If set to a menu, the player may be kicked on join and other plugins that make use of menus may stop working.
* `clear-inv` doesn't work
* Players can take items out of the menu in some cases

# 2.0.0-rc1
* `enchanted` only works on some client and/or server versions
* Connector system does not work
* The `open-on-join` option can't be used. If set to a menu, the player may be kicked on join and other plugins that make use of menus may stop working. 
* `clear-inv` doesn't work
* Players can take items out of the menu in some cases

# 1.4.4
* `cancel-click-event: true` prevents players from clicking on items half of the time (set it to false)
* `clear-inv` doesn't work
* `enchanted` only works on some client and/or server versions
* You can't use any 1.13+ items
* The `open-on-join` option can't be used. If set to a menu, the player may be kicked on join and other plugins that make use of menus may stop working. 
* This version does not work on 1.14
* `item-count` does not work for non-server items
* Using placeholders in the hotbar item name breaks the server selector
* Using head:auto or head:Player for the hotbar item breaks the server selector
* Players can take items out of the menu in some cases 

# Older versions
No idea. Why would you use them?