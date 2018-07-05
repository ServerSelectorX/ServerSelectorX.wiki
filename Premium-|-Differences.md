Comparison table: https://derkades.xyz/ssx/comparison.html

* No longer depends on an external server (api.minetools.eu) for getting server data
* Uses a connector plugin to get data from servers
* Addon support - You can now add custom placeholders using addons. This also means integration with game plugins to show game status (e.g. "Waiting for players" or "In deathmatch")
* Fixed compatibility with some 1.7 servers
* Added permission to /ssx reload
* Permissions per icon/server in the selector
* Configuration files are now stored in memory instead of loading from disk every time they are accessed. This means that you need to do /ssx reload when modifying files now.
* Placeholders are updated while the menu is open.
* Different teleportation message if server is offline (https://github.com/ServerSelectorX/ServerSelectorX/issues/58)
* Action for running a console command
* Option to give players speed on join, with an item in a menu to toggle it
* Menu item for showing and hiding players
* Enchanted option is fixed
* Fixed bug where players are able to take items out of the menu in some rare cases
* 100% compatible with 1.7.10
* Can run on older versions of java (free version requires Java 7u111+ or 8u101+)
* Option to hide flags (hides useless text such as "x attack damage" for swords)
* {player} placeholder to show player name
* Web API to get server status (for developers)
* Multiple actions support (coming soon)

Note: The premium version is a little more complicated to install. It won't be hard if you just follow the [installation instructions](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Premium-%7C-Installation-Instructions). Feel free to ask questions in the discord server.