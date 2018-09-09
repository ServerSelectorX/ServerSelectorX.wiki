**Please read these instructions carefully, even if you miss a small thing it can and probably will stop the plugin from working.**

There is a bug with 1.3.0 that it does not create a folder for config files. Please create an empty `ServerSelectorX` folder before installing.

### Fresh install
Put ServerSelectorX-Premium-1.x.x in your hub server.
### Updating from the free version
[Read this wiki page.](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Premium-%7C-Updating-from-free)
### Updating from a previous ServerSelectorX Premium version
[Read this wiki page.](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Premium-%7C-Update-instructions)
***

## Enabling placeholders and online/offline status
This guide is for ServerSelectorX-Premium 1.3.0/1.4.0-beta/1.4.1/1.4.2 with ServerSelectorX-Connector 1.3.x
![ServerSelectorX-Connector explanation diagram](https://i.imgur.com/6DRYTlA.png)

SSX-Connector is a plugin you install on all your servers. SSX-Connector sends information about the server to the hub server, so ServerSelectorX can display it.

Download the latest version of SSX_Connector from `#files` in discord.
1. Install SSX_Connector in all servers your compass connects to. Don't put the plugin in your hub server(s) unless you have your hub server(s) in your server selector.
2. Reload/restart/start the servers
3. Stop the servers
4. Open `Hub/plugins/ServerSelectorX/config.yml` and set the port to a free port. You may need to contact your hosting.
5. Open `Hub/plugins/ServerSelectorX/servers.yml` and generate a key for every spigot server. You don't have to use the provided website, but it is an easy way to get very secure passwords. **You have to use a different key for every server and you must use the server name as in BungeeCord** (use /glist in game to see a list of server names)
6. Open `Every-Server/plugins/SSX-Connector/config.yml`. Add your hub servers to the list of addresses in ip:port format. ip is the ip of your hub server, port is the port you configured in ServerSelectorX config.yml.
7. Set the generated key in config.yml
8. Start all servers.
9. You should see in the hub console that the servers have connected, and in the target server console that it has connected to the server.
10. Now that you know that is working, you can disable these messages in your hub console to reduce spam. Set `log-pinger` to `false` in config.yml.

## Installing addons for even more placeholders (optional)
Addons for SSX-Connector add more placeholders.
1. Download the latest version (highest number) here: https://github.com/ServerSelectorX/Connector-Addons/releases (download source code zip)
2. Extract in a new folder
3. Put all addons you want in `/plugins/SSX-Connector/addons`. Your SSX-Connector directory should look like this:
```
SSX-Connector
└── addons
    ├── ExampleAddon
    │   ├── code.class
    │   └── info.yml
    └── OtherAddon
        ├── code.class
        └── info.yml
```
Note: Do not copy the zip into the addons folder, copy folders inside that zip into the addons folder.