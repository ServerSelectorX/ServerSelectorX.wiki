![ServerSelectorX-Connector explanation diagram](https://i.imgur.com/6DRYTlA.png)

This guide is for ServerSelectorX-Premium 1.3.0/1.4.x/2.0.0 with ServerSelectorX-Connector 1.3.x. It may be inaccurate for older or newer versions.

SSX-Connector is a plugin you install on all your servers. SSX-Connector sends information about the server to the hub server, so ServerSelectorX can display it. (as illustrated in the diagram above)

Video walkthrough (no commentary): https://www.youtube.com/watch?v=b1XiVWF0j64

Download the latest files from SpigotMC: https://www.spigotmc.org/resources/serverselectorx-premium.63855/
1. Install SSX_Connector in all servers your compass connects to. Don't put the plugin in your hub server(s) unless you have your hub server(s) in your server selector.
2. Reload/restart/start the servers
3. Stop the servers
4. Open `Hub/plugins/ServerSelectorX/config.yml` or `Hub/plugins/ServerSelectorX/ssx.yml` and set the port to a free port. You may need to contact your hosting.
5. Open `Hub/plugins/ServerSelectorX/servers.yml` and generate a key for every spigot server. You don't have to use the provided website, but it is an easy way to get very secure passwords. **You have to use a different key for every server and you must use the server name as in BungeeCord** (use /glist in game to see a list of server names)
6. Open `Every-Server/plugins/SSX-Connector/config.yml`. Add your hub servers to the list of addresses in ip:port format. ip is the ip of your hub server, port is the port you configured in ServerSelectorX config.yml.
7. Set the generated key in config.yml
8. Start all servers.
9. You should see in the hub console that the servers have connected, and in the target server console that it has connected to the server.
10. Now that you know that is working, you can disable these messages in your hub console to reduce spam. Set `log-pinger` to `false` in config.yml.

## Installing addons for more placeholders
This is optional, but highly recommended. ServerSelectorX-Premium can integrate with many plugins on your server to provide detailed information such as game status.

Please see [this](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Premium-%7C-Addon-installation) wiki page.

## Questions and answers
### What is a free port?
A free port is a port that is not used by a Minecraft server (or any other type of server). If you host the servers yourself, you can enter any random number between 1023 and 65535. It is recommended to use the default port when available. If you are using shared hosting (where you get access to a control panel) you need to ask your server host for an extra port, which they should give you for free. If you are using Pterodactyl panel, see [this wiki article](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Using-SSX-premium-with-Pterodactyl-panel)
### What if I have multiple hub servers?
See [this wiki article](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Premium-%7C-ServerSelectorX-in-multiple-servers)