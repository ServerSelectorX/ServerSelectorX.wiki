* This guide is for ServerSelectorX-Premium 1.4.4/2.0.0-rc*(-legacy) with ServerSelectorX-Connector 1.3.x. It may be inaccurate for older or newer versions. 
* Video walkthrough (no commentary): https://www.youtube.com/watch?v=b1XiVWF0j64
* [Diagram](https://i.imgur.com/6DRYTlA.png)
* For installation instructions for v2.0.0-beta(-legacy) go [here](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Installing-SSX-Connector)

## Introduction
To send players to a server when they click on an item, ServerSelectorX uses BungeeCord. BungeeCord does not provide advanced server information. To get detailed server status and information, ServerSelectorX uses the 'SSX-Connector' plugin. This plugin should be installed on all servers that players can teleport to using a menu. For example, if you have ServerSelectorX installed in your hub server with options to go to a survival and pvp server, SSX-Connector should be installed in the survival and pvp server.

## Configuring ServerSelectorX
To receive data from SSX-Connector, ServerSelectorX needs a port for the network requests to go over. This port can be any port between 1024 and 65536, as long as it is not used by another application. That means that you cannot enter your Minecraft server port. Configure the port in ssx.yml. (config.yml for version 1.4.4)

Secondly, we need to add all servers with the connector plugin to the `servers.yml` file in the ServerSelectorX folder. Each server needs a unique `key` (password). It is recommended to use the [provided key generator](http://derkades.xyz/ssx/key-generator.html), but a key is just a string of random characters so feel free to generate one by smashing on your keyboard if you so please. When you're done, the file should look about the same as the default config, but with your server names. Please note that the server names should be exactly the same as in your bungeecord config file, including capitalization.

## Configuring SSX-Connector
After installing SSX-Connector on all servers that it needs to be installed in, it needs to be configured to send data to your ServerSelectorX instance. Enter the address(es) of your ServerSelectorX instance(s) in config.yml. An address is an ip address, followed by a colon, followed by a port number. The ip address is the ip address of the server that it's installed in, the port is the port number that you have entered in ssx.yml.

In the config.yml file you should also enter the key for this server, as you have configured it in servers.yml.

## Testing
Use `/ssx reload` and `/ssxc reload` to reload configuration files for ServerSelectorX and SSX-Connector respectively. You should see no console messages from SSX-Connector, and you should see messages from ServerSelectorX that it is receiving data from all your servers (assuming that `log-pinger` is still set to true in global.yml).

## Installing addons for more placeholders
This is optional, but highly recommended. ServerSelectorX-Premium can integrate with many plugins on your server to provide information such as game status for a skywars plugin.

Please see [this](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Premium-%7C-Addon-installation) wiki page.

## Additional notes and troubleshooting tips
* The port you are using must not be used by anything else. Don't use your Minecraft server port.
* In the connector config file, enter the SSX port, not the Minecraft server port
* If you are using shared hosting (where you get access to a control panel only) you need to ask your server host for an extra port on every server with ServerSelectorX. SSX-Connector does not require a port, since it only connects to a port.
* If you are using Pterodactyl panel, see [this wiki article](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Using-SSX-premium-with-Pterodactyl-panel)
* If you are using ServerSelectorX on more than one server and need more explanation than this wiki page, click [here](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Premium-%7C-ServerSelectorX-in-multiple-servers)
* Does SSX-Connector give an "unexpected end of file" error? Read [this](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Common-issues#ssx-connector-unexpected-end-of-file-from-server)