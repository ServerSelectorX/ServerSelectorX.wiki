Comparison table: https://derkades.xyz/ssx/comparison.html

Differences:
* Server pinging has been removed. Server information is now sent from other servers to your hub server with a plugin. Read more about in the [installation instructions](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Premium-%7C-Installation-Instructions). TLDR; updates every few seconds. (free version is really slow and gets even slower when you have many servers)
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