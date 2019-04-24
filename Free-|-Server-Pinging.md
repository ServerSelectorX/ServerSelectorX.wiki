**Not working or slow? Use the premium version which has a way faster system that does not use an external server. Available on SpigotMC buy it here: https://www.spigotmc.org/resources/serverselectorx-premium.63855/**

## Why should I enable server pinging?
* It enables `{online}`, `{max}`, `{motd}` and `{ping}` placeholders
* It allows you to change the item depending on whether the server is server online or offline, and motd
* It enables the change-item-count option
### Disadvantages
* It requires some setup and basic knowledge of networking
* May not work on some server hosts (but works on 99% of them)
* Does not work with the plugin SubServers (the premium version does work with SubServers)

# Setup guide
Enter the (external, NOT localhost!) IP and port for that server and set `ping-server` to true
```
ping-server: true
ip: 54.254.14.655
port: 26542
```

## Troubleshooting
Not working? Try this (in no particular order):
* Make sure that you did not enter localhost in the IP field.
* Make sure that the port is open (port forwarded)
* If the menu does not open at all, you've made a configuration error unrelated to server pinging. 
* Make sure you aren't using localhost or an internal ip address
* Wait ~30 seconds after reloading
* Add the spigot server to your server list (Minecraft client) and see if it works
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