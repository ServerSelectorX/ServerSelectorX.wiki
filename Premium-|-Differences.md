# Server pinging
The free version uses an external API to ping servers for server status, online players, and the motd. It does every server sequentially. The requests take time and it needs to wait in between requests to avoid overloading the API. The premium version works locally. It uses a connector plugin on all servers to send data directly to ServerSelectorX. All servers send data on a configurable interval to ServerSelectorX at the same time, so it stays fast even if you have a lot of servers. Because it is a plugin, it can send more information than the vanilla query provides. For example, it can send placeholderapi placeholders, the status of a bedwars game or a pvp leaderboard. The menu even updates while it is open. The interval is configurable, by default every 4 seconds, fastest possible every second.

# Other features (I'll write detailed explanations for everything soon)
* No longer depends on an external server (api.minetools.eu) for getting server data, uses a connector plugin to get data from servers
* Addon support - You can add custom placeholders using addons. This also means integration with game plugins to show game status (e.g. "Waiting for players" or "In deathmatch"). Addons: https://github.com/ServerSelectorX/Connector-Addons
* Placeholders are updated every second, even while the menu is open.
* Supports multiple actions
* Configuration synchronisation between servers (2.0.0+)
* Different teleportation message if server is offline
* Many more actions, such as: console command, speed effect, invisibility effect, player hider
* Option to give players speed or invisibility on join
* Menu item for showing and hiding players
* Added an option to make items glow (enchanted but without enchantments)
* Fixed bug where players are able to take items out of the menu in some rare cases
* 100% compatible with 1.7.10 - 1.12.2
* Can run on older versions of java (free version requires Java 7u111+ or 8u101+)
* Option to hide flags (hides useless text such as "x attack damage" for swords)
* {player} placeholder to show player name
* Web API to get server status (for developers)
* Added permission to /ssx reload
* Permissions per icon/server in the selector
* Configuration files are now stored in memory instead of loading from disk every time they are accessed. This means that you need to do /ssx reload when modifying files now.
* More advanced dynamic sections: instead of only being able to change the item based on motd, you can now change the item based on any placeholder.