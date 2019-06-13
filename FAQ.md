# SSX Connector: Unexpected end of file from server
This error appears when:
* ServerSelectorX is still starting or has shut down during communication (you may see the error appear once or twice when stopping, starting, restarting or reloading the server)
* You accidentally entered the Minecraft port instead of the ServerSelectorX port in your SSX-Connector config file. ServerSelectorX runs on its own port!
* A Minecraft server is running on the port used by ServerSelectorX. Did you use a free port for ServerSelectorX? When using Pterodactyl Panel, make sure that the ServerSelectorX port is not set to primary in the allocations tab.

# Teleport to spawn when going back to the hub server
Use this plugin: https://www.spigotmc.org/resources/spawnx.46890/

# My menu does not open
Make sure that you
1. Are using the correct version of ServerSelectorX for your Minecraft server version
1. Are using correct [item names](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Item-names) 
1. Have not misplaced or left out options, check the wiki page for [free](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Free-%7C-Items-in-the-server-selector) or [premium](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Menu-items-premium).
