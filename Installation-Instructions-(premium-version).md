Put ServerSelectorX in your hub server. That's the only thing you need to do for basic functionality. You won't be able to use placeholders and your servers will always be offline.

## Enabling custom placeholders and online/offline status
1. Install SSX_Connector on all servers your compass connects to. Don't put the plugin in your hub server.
2. Reload/restart/start the servers
3. Stop the servers
4. Download the latest .zip or .tar.gz with addons from https://github.com/ServerSelectorX/Connector-Addons/releases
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
7. Open `Hub/plugins/ServerSelectorX/pingers.yml` and add a new port for every server. You must use the same name as in BungeeCord config.yml
8. Open `Every-Server/plugins/SSX-Connector/config.yml`. Set `ip` to the ip of your hub server, set `port` to the port you specified in `pingers.yml`.
9. Start all servers.
12. You should see in the hub console that the servers have connected, and in the target server console that it has connected to the server.