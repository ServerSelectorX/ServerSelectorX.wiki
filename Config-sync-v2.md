# Introduction
Using config sync, ServerSelectorX can retrieve files and directories from other servers. For example, ServerSelectorX in your survival server can retrieve menu files from ServerSelectorX in your hub server. This is useful if, for example, you want to have a /server command to open a menu with servers to go to on all servers, without copying config files to all servers every time you make an edit.

Config sync is one way. That means there should be one 'master' server where you edit configuration files. The other servers ('slaves') pull configuration files from this master server.

# Configuration
The configuration file is located in `plugins/ServerSelectorX/config/sync.yml`. To enable config sync, set `enabled` to true and set the address to the address of the 'master' ServerSelectorX instance. (so for example the ip address of the hub server and the port specified in `/Hub/plugins/ServerSelectorX/api.yml`)

## Choosing which files to sync
Add all files you want to sync to the `files:` list, and directories where you want to sync all files to the `directories:` list. Examples:
```yaml
files:
 - 'config/effects.yml' # sync effects.yml file
 - 'menu/default.yml' # sync default.yml file in menu directory
 - 'item/default.yml' # sync default.yml file in item directory
 - '../../spigot.yml' # sync spigot.yml file
directories:
 - 'menu' # Sync all menus
 - 'command' # Sync all commands
 - '../../plugins' # sync entire plugins directory (don't do this)
```

# Additional notes
* With ServerSelectorX on multiple servers, don't forget to point your SSX-Connector may require [some extra setup](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Menus-in-multiple-servers-premium).

* If you are using pterodactyl, make sure to use the correct IP address: `172.18.0.1`. Read more here: [Using SSX-Connector with Pterodactyl Panel](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Using-SSX-premium-with-Pterodactyl-panel).

* You can probably ignore the password option. [Premium security explained](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Premium-security).