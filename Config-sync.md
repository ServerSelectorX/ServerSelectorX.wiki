This wiki page is outdated, please go to https://github.com/ServerSelectorX/ServerSelectorX/wiki/Config-sync-v2

# Introduction
When config sync is enabled, ServerSelectorX can retrieve configuration files from a different instance of ServerSelectorX. For example, ServerSelectorX in your survival server can retrieve configuration files from ServerSelectorX in your hub server. This is useful if, for example, you want to have a /server command to open a menu with servers to go to on all servers, without copying config files to all servers every time you make an edit.

Config sync is one way. That means there should be one 'master' server where you edit configuration files. The other servers pull configuration files from this master server.

# Configuration
The options for config sync are in `ssx.yml`. By default:
```yaml
# Retrieve configuration files from another server
# Warning: enabling this will delete whitelisted configuration files
# and ALL menu files, regardless of the whitelist setting
config-sync:
  enabled: false
  
  # Server to retrieve configuration files from
  address: '123.45.67.89:9782'
  
  # To whitelist all menu files, add menu:all
  whitelist:
   - servers
   - global
   - menu:default
   - menu:skywars
   
  # Don't give the players any items (they will only be able to use commands to open menus).
  disable-items: true
```

To enable config sync, set `enabled` to true and set the address to the address of the 'master' ServerSelectorX instance. (so for example the ip address of the hub server and the port specified in `/Hub/plugins/ServerSelectorX/ssx.yml`

# Customization
You may not want to sync all files. For example, if you have speed enabled in global.yml, you do probably do not want players in your survival server to get that effect like they do in your hub server. You can add the following options to the whitelist: `servers` (servers.yml), `global` (global.yml), `menu:all` (menu/*), `menu:namehere` (menu/namehere.yml).

To disable items for a server, set `disable-items` to `true`. When items are disabled, it means that only the command will work to open the menu, even when an item is enabled for a menu. That way you can use the same menu file for your hub server and other servers, while only giving players in the hub server an item.

# Additional notes
* With ServerSelectorX on multiple servers, don't forget to point your SSX-Connector instances to all ServerSelectorX instances! [Read more here](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Premium-%7C-ServerSelectorX-in-multiple-servers).
* If you are using pterodactyl, make sure to use the correct IP address: `172.18.0.1`. Read more here: [Using SSX-Connector with Pterodactyl Panel](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Using-SSX-premium-with-Pterodactyl-panel).
* How often configuration files are synchronised depends on your ServerSelectorX version. In v2.0.0-rc*, configuration files are synced on server startup only. In v2.0.0+, they are synced on server startup and every hour.