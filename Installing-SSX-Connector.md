* This guide is for ServerSelectorX-Premium 2.0.0 (not the rc versions!) with ServerSelectorX-Connector 2.0.0. It may be inaccurate for older or newer versions.

## Introduction
To send players to a server when they click on an item, ServerSelectorX uses BungeeCord. BungeeCord does not provide advanced server information. To get detailed server status and information, ServerSelectorX uses the 'SSX-Connector' plugin. This plugin should be installed on all servers that players can teleport to using a menu. For example, if you have ServerSelectorX installed in your hub server with options to go to a survival and pvp server, SSX-Connector should be installed in the survival and pvp server.

## Configuring ServerSelectorX
To receive data from SSX-Connector, ServerSelectorX needs a port for the network requests to go over. This port can be any port between 1024 and 65535, as long as it is not used by another application. That means that you cannot enter your Minecraft server port. Configure the port in api.yml (in the config directory). Use `/ssx reload` to reload the configuration file.

## Configuring SSX-Connector
After installing SSX-Connector on all servers that it needs to be installed in, it needs to be configured to send data to your ServerSelectorX instance(s). Enter the address(es) of your ServerSelectorX instance(s) in config.yml. An address is an ip address, followed by a colon, followed by a port number (e.g. `127.0.0.1:9782`). The IP address is the IP address of the server that ServerSelectorX is installed in, the port is the port number that you have entered in api.yml. Use `/ssxc reload` to reload the configuration file.

## Testing
Check that SSX-Connector is sending data to ServerSelectorX using the `/ssxc status` command. You can use the `/ssx status` command to check if ServerSelectorX is receiving data. If it doesn't work, check the troubleshooting steps [below](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Installing-SSX-Connector#additional-notes-and-troubleshooting-tips)

## Installing addons for more placeholders
Addons provide more placeholders, mainly placeholders from other plugins. You should only install addons you'll actually use and remove addons if you no longer use them, to reduce performance impact.

1. Download the [latest addons archive](https://github.com/ServerSelectorX/Connector-Addons/archive/v2.zip) (spigot only)
2. Addons consist of a `.class` file and optionally a `.yml` file. You can ignore any other files, unless you know what they are for and need them. The `README.md` file contains information on how to write an addon.
3. Look through the list of addons to see if you want to install any on your server. For those addons, drag the `.class` file, and `.yml` file if they have one, to the `plugins/SSX-Connector/addons` folder.
4. Restart or reload the server
5. Use `/ssxc addons` to check if the addons were installed successfully. Use `/ssxc placeholders <addon>` to see which placeholders the addon has added.
6. Change configuration files for addons to your liking, and use `/ssxc reload` to reload.

## Additional notes and troubleshooting tips
* The port you are using must not be used by anything else. Don't use your Minecraft server port.
* In the connector config file, enter the SSX port, not the Minecraft server port
* If you are using shared hosting (where you get access to a control panel only) you need to ask your server host for an extra port on every server with ServerSelectorX. SSX-Connector does not require a port, since it only connects to a port.
* If you are using Pterodactyl panel, see [this wiki article](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Using-SSX-premium-with-Pterodactyl-panel)
* If you are using ServerSelectorX on more than one server and need more explanation than this wiki page, click [here](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Premium-%7C-ServerSelectorX-in-multiple-servers)
* Does SSX-Connector give an "unexpected end of file" error? Read [this](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Common-issues#ssx-connector-unexpected-end-of-file-from-server)

## Sponge version
* The Sponge version was made to be as similar to the spigot version as possible. You should be able to follow this guide for setting it up, except for a few minor differences such as HOCON vs YAML configuration format.
* Addons made for Spigot will not work on Sponge.