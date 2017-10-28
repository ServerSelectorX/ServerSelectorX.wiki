Put ServerSelectorX in your hub server. That's the only thing you need to do for basic functionality. You won't be able to use placeholders and your servers will always be offline.

## Enabling custom placeholders and online/offline status
1. Install SSX_Connector on all servers your compass connects to. Don't put the plugin in your hub server.
2. Reload/restart/start the servers
3. Stop the servers
4. Download the latest .zip or .tar.gz with addons from https://github.com/ServerSelectorX/Connector-Addons/releases
5. Extract in a new folder
6. Put all addons you want in /plugins/SSX-Connector/addons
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
7. open /plugins/SSX-Connector/config.yml
8. Change `ip` to the ip of your hub server. If your servers are on the same machine, use `localhost` or `127.0.0.1`
9. Leave the port at default. If you want to use a different port, change it in your hub server as well (hub/plugins/ServerSelectorX/server.yml)
10. Change `server-name` to the server name as in BungeeCord config.yml.
11. Start all servers.
12. You should see in the hub console that a new client has connected, and in the target server console that it has connected to the server.