This page will be deleted when this version releases to spigot.
Want to beta test this version? Send me a message on discord.

Changes:
* Server pinging has been removed. Server information is now sent from other servers to your hub server with a plugin. Read more about it here: https://github.com/ServerSelectorX/ServerSelectorX/wiki/Installation-Instructions and get addons here: https://github.com/ServerSelectorX/Connector-Addons. This new method is WAY faster!
* Addon support - You can now add custom placeholders using addons. This also means integration with game plugins to show game status (e.g. "Waiting for players" or "In deathmatch")
* Fixed compatibility with some 1.7 servers
* Added permission to /ssx reload
* Configuration files are now stored in memory instead of loading from disk every time they are accessed. This means that you need to do /ssx reload when modifying files now.
* A lot of small changes that make the plugin a tiny bit better

Coming very soon:
* Placeholders in the server selector updating while it is open (https://github.com/ServerSelectorX/ServerSelectorX/issues/47)
* Multiworld support (https://github.com/ServerSelectorX/ServerSelectorX/issues/40)