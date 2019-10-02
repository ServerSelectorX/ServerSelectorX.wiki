The Premium version contains all [free version features](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Free-%7C-Features) and..

# Server pinging
The free version uses an external API to ping servers for server status, online players, and the motd. It does every server sequentially. The requests take time and it needs to wait in between requests to avoid overloading the API. 

The premium version **works locally**. It uses a connector plugin on all servers to send data directly to ServerSelectorX. All servers send data on a configurable interval to ServerSelectorX at the same time, so it stays fast even if you have a lot of servers. The interval is configurable, by default every 4 seconds, **fastest possible every second**.

Because it is a plugin, it can send **more information than the vanilla query provides**. For example, it can send PlaceholderAPI placeholders, the status of a bedwars game or a pvp leaderboard. The **menu updates while it is open**. 

[Addon support](https://github.com/ServerSelectorX/Connector-Addons) - You can add custom placeholders using addons. This also means integration with game plugins to show game status (e.g. "Waiting for players" or "In deathmatch").

# Actions
* More [built-in actions](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Premium-actions)
* API to register more actions
* Specify multiply actions
* Add a hotbar item that runs a custom action instead of opening a menu
* Run different actions for each section (online, offline, dynamic sections)

# Configuration synchronisation
The premium version can retrieve configuration files from other servers, so you don't have to update every config file manually every time you make a change.

# Effects
* Actions for speed, invisibility and a player hider
* Options to set the above on join

# Items
* Enchanted items
* Hide flags (hides text such as "x attack damage" for swords)

# Version compatibility
* Same Minecraft version compatibility as the free version, basically any version you'd want: 1.7.10, 1.8.x, 1.9.x, 1.10.x, 1.11.x, 1.12.x, 1.13.x, 1.14.x
* Can run on older versions of Java (free version requires Java 8u101+). It won't run on versions lower than JRE8 though.

# Developer APIs
* Web API to get server status and placeholders
* Java API to get server status and placeholders (coming soon)
* Java Addon API for SSX-Connector
* Java API to add custom actions

# Permissions
Set permissions for menus, or even individual icons. You can also change the item type, name, lore, etc. based on whether the player has a permission.

# Dynamic items
You can change the item (type, name, lore, enchanted, actions) based on permissions or any server placeholder!