**Please read these instructions carefully, even if you miss a small thing it can and probably will stop the plugin from working.**

There is a bug with 1.3.0 that it does not create a folder for config files. Please create an empty `ServerSelectorX` folder before installing.

### Fresh install
Put ServerSelectorX-Premium-1.x.x in your hub server.
### Updating from the free version
[Read this wiki page.](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Premium-%7C-Updating-from-free)
### Updating from a previous ServerSelectorX Premium version
[Read this wiki page.](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Premium-%7C-Update-instructions)
***

## Enabling custom placeholders and online/offline status
This guide is for ServerSelectorX-Premium 1.2.0 with ServerSelectorX-Connector 1.2.0
1. Install SSX_Connector in all servers your compass connects to. Don't put the plugin in your hub server.
2. Reload/restart/start the servers
3. Stop the servers
4. Download https://github.com/ServerSelectorX/Connector-Addons/archive/3.zip
5. Extract in a new folder
6. Put all addons you want in `/plugins/SSX-Connector/addons`. Your SSX-Connector directory should now look like this:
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
7. Open `Hub/plugins/ServerSelectorX/config.yml` and set the port to a free port. You may need to contact your hosting.
8. Open `Hub/plugins/ServerSelectorX/servers.yml` and generate a key for every spigot server. You don't have to use the provided website, but it is an easy way to get very secure passwords. **You have to use a different key for every server and you must use the server name as in BungeeCord** (use /glist in game to see a list of server names)
9. Open `Every-Server/plugins/SSX-Connector/config.yml`. Add your hub servers to the list of addresses in ip:port format. ip is the ip of your hub server, port is the port you configured in ServerSelectorX config.yml.
10. Set the generated key in config.yml
11. Start all servers.
12. You should see in the hub console that the servers have connected, and in the target server console that it has connected to the server.