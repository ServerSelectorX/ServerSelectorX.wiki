ServerSelectorX provides the menu, so install ServerSelectorX on every server where you want menus. Each ServerSelectorX instance needs its own port. Edit `api.yml` and enter a unique port number for each instance. To get server status working, make sure to point SSX-Connector to all new ServerSelectorX instances as well.

Example:

## Server 1
api.yml
```yaml
port: 3000
```

connector config.yml
```
addresses:
 - 127.0.0.1:3000
 - 127.0.0.1:3001
```

## Server 2
api.yml
```yaml
port: 3001
```

connector config.yml
```
addresses:
 - 127.0.0.1:3000
 - 127.0.0.1:3001
```

## Config sync

The [Config sync](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Config-sync-v2) feature helps to synchronize menu config files between servers. 