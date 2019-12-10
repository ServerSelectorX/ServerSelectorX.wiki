You may want to install ServerSelectorX in multiple servers so you can add custom menus, commands, and items to that server. You can also choose to [sync them from another server](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Config-sync-v2).

To get server status working on this ServerSelectorX instance as well, make sure to point all SSX-Connector instances to this ServerSelectorX instance as well. This ServerSelectorX instance will need a different port from the other ServerSelectorX instance(s).

Example

# Server 1
ssx.yml
```yaml
port: 3000
```

connector config.yml
```
addresses:
 - 127.0.0.1:3000
 - 127.0.0.1:3001
```

# Server 2
ssx.yml
```yaml
port: 3001
```

connector config.yml
```
addresses:
 - 127.0.0.1:3000
 - 127.0.0.1:3001
```