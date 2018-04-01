**Not working or slow? Use the premium version which has a way faster system that does not use an external server. Available in discord for €4,99 https://discord.gg/fapHz4Z**

## Why should I enable server pinging?
* It enables `{online}`, `{max}`, `{motd}` and `{ping}` placeholders
* It allows you to change the item depending on server online/offline and motd
* It enables the change-item-count option
### Disadvantages
* It requires some setup and basic knowledge of networking
* May not work on some server hosts (but works on 99% of them)
* Does not work with the plugin SubServers (the premium version does work with SubServers)

# Setup guide
Enter the (external) IP and port for that server and set `ping-server` to true
```
ping-server: true
ip: 54.254.14.655
port: 26542
```

## Troubleshooting
Not working? Try this (in no particular order):
* Menu not opening at all? Check for errors in your console, it is probably [one of these](https://github.com/ServerSelectorX/ServerSelectorX/wiki/FAQ#my-menu-is-no-longer-opening-after-making-config-changes).
* Make sure you aren't using localhost or an internal ip address
* Wait ~30 seconds after reloading
* Add the spigot server to your server list (Minecraft client) and see if it works
* Go to https://api.minetools.eu/ping/ip/port (replace ip and port). If you get an error that should help you solve the issue. If the website works but the plugin doesn't, either there is a bug in the plugin (unlikely) or you/your host has configured something in a very weird way. I probably can't help you with that.

## Securing
This step is very important. If you do not have a proper firewall setup, **you must install the plugin IPWhitelist on all your servers** to prevent people from joining the server directly instead of through BungeeCord. If you don't do this, hackers can login with your username and destroy your server. (This is not a flaw with ServerSelectorX)