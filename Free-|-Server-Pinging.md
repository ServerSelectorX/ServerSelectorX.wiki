**Not working or slow? Use the premium version which has a way faster system that does not use an external server. Available on SpigotMC buy it here: https://www.spigotmc.org/resources/serverselectorx-premium.63855/**

## About
When server pinging is turned on, ServerSelectorX will ping your servers for information such as whether it is online, the number of players online, and motd. It uses an external service (api.minetools.eu).

With server pinging enabled, you will be able to use the `{online}`, `{max}`, `{motd}` and `{ping}` placeholders. It is required for the change-item-count option. Enabling server pinging will also mean that the plugin will use the online or offline section depending on whether your server is online or not, instead of always using the online section.

## Configuration
Set ping-server to true, and enter your server ip and port. This is the ip and port of the server that the item sends players to, not your bungeecord server. Please note that you cannot use localhost or an internal ip address here, because ServerSelectorX uses an external service to ping the servers. That also means that your servers need to be port forwarded. The [premium version](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Premium) uses a different way to get server information that can work locally.

## Common pitfalls / "wHY iT no wORk??"
* Does not work with the plugin SubServers (the premium version does work with SubServers)
* Make sure that you did not enter localhost (or any other ip address that is not accessible externally) in the IP field.
* Make sure that the port is open (port forwarded)
* Keep in mind that it can take some time (10 seconds to a minute) for server status to update.
* If the menu does not open at all, you've made a configuration error unrelated to server pinging. 
* Add the ip address and port to your server list (Minecraft client) and see if it works
* Go to https://api.minetools.eu/ping/ip/port (replace ip and port). If you get an error that should help you solve the issue. If the website works but the plugin doesn't, either there is a bug in the plugin (unlikely) or you/your host has configured something in a very weird way. I probably can't help you with that.

## Securing
This step is very important. Your servers should not be accessible outside of your network. Unfortunately, server pinging requires it (in the free version). Your servers need to be able to be pinged, without players being able to join. You can protect your server in many ways, here are some examples:

* On linux or freebsd, use a firewall application (e.g. [ufw](https://wiki.ubuntu.com/UncomplicatedFirewall) ([digitalocean article](https://www.digitalocean.com/community/tutorials/how-to-setup-a-firewall-with-ufw-on-an-ubuntu-and-debian-cloud-server)) or [ipfw](https://www.freebsd.org/doc/handbook/firewalls-ipfw.html)) and allow requests from `api.minetools.eu` (and block everything else)
* Install the plugin [IPWhitelist](https://www.spigotmc.org/resources/ipwhitelist.61/) on all your servers (this will block players joining, but still allow pinging). After installing the plugin, whitelist your Bungeecord server's IP address using `/ipwl addip <ip>`

**If you don't do this, hackers can login with your username and will have all permissions (the server thinks they're you!)**, because your servers are in offline mode.

Example command for ufw
```
sudo ufw allow from api.minetools.eu proto tcp to any port 25570
```