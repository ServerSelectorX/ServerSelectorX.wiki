# 2.0.0 [in beta]
- 1.14 support (a legacy version for 1.8-1.13 is available)
- [Improved per-icon permissions system](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Per-icon-permissions-premium)
- Redesigned config file
- Enchantments that finally actually work
- General performance and 'user friendliness' improvements.
- Configuration file synchronization system
- Support for per-player placeholders (not yet supported by SSX-Connector)

# 1.4.4
- Fixed players being able to bypass plugins like worldguard and use items/open chests when they were not supposed to
- Only open server selector if item type and item name matches. A normal compass or a compass from another plugin will no longer open the menu. (only if the item name is the same as the item name in your config file)
- Add glass/wool/clay color animation feature: set data value to -1 and it will choose a random data value every second.

# 1.4.3-beta
- Added option to cancel click event (e.g. to not equip armor if you are using it for your server selector item)
- Added {globalOnline} placeholder (amount of players online in all servers combined)
- Added option to configure server offline timeout (the amount of time without a ping from SSX-Connector before a server is considered offline)
- Added support for player heads for the hotbar server selector item
- Added {player} placeholder in item name and lore of hotbar items
- Added PlaceholderAPI support for item name and lore of hotbar items
- Added option to open a server selector when the player joins the server
- Added permission to bypass the inventory clear on join feature
- Fixed items disappearing when no players are online and dynamic-item-count is set to true
- Added support for multiple actions
- Fixed error on shutdown when the ServerSelectorX could not bind to the specified port
- Added option to set item material to NONE to hide items in the menu (for example set this in the offline section only to hide a server when it is not online)
- Fixed potion effect support for 1.7.10
- Stop web server on reload (you should now be able to reload your server without ServerSelectorX refusing to work afterwards)

# 1.4.2
- Fixed players being able to take items out of the menu when spamming the command
- Config cleanup

# 1.4.1
- Fixed server selector not opening without explicit permission
- Fixed permissions

# 1.4.0
- Fixed compatibility with 1.7 and some 1.8 servers
- Hide flags (hides useless text such as "x attack damage" for swords)
- Don't open menu if another plugin cancels right click action
- (and everything from the beta)

# 1.4.0-beta
- Added speed toggle, invisibility toggle, hide other players toggle.
- You can also turn all these options on or off on join
- Or in the server selector: https://github.com/ServerSelectorX/ServerSelectorX/wiki/Actions
- Added consolecmd: action
- Fixed bug where normal text in the item name was replaced, even without {}
- Added {player} placeholder for item name and item lore
- Added web api for developers (if you are curious feel free to ask about it in #premium )
- Assume action: none if no action is specified and item: " " if not specified (so you can remove it from your config to reduce clutter)
- Added dynamic item count feature (like in the free version)
- Fixed folder not creating on fresh install

# 1.3.0
- You can now stop players from connecting to servers if they are offline, and send them a configurable message
- Added configuration options for opening the server selector with right/left click
- Enchantments now work for all items
- Added option to clear inventory before adding items on join
- Added {total} placeholder for icons that open a submenu. It will display the total player count of all servers in the submenu.
- Default server selector file cleanup (you will not notice this if you are upgrading)
- Several errors have been fixed as well
Update instructions: https://github.com/ServerSelectorX/ServerSelectorX/wiki/Premium-%7C-Update-instructions#120-to-130