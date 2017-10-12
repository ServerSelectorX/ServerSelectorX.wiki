This page is for 3.3.0

# Why should I enable server pinging?
* It enables `{max}`, `{motd}` and `{ping}` placeholders (`{online}` works without server pinging)
* It allows you to change the item depending on server online/offline and motd
## Disadvantages
* It requires some setup
* It is slower. This does not mean lag, it means that server information in the menu will update less frequently

# Setup guide
1. Make sure the server is accessible from the outside (port forwarded, firewall, etc.)
2. VERY IMPORTANT: If you do not have a proper firewall setup, **you must install the plugin IPWhitelist on all your servers** to prevent people from joining the server directly instead of through BungeeCord. If you don't do this, hackers can login with your username and destroy your server.
3. Enter your external IP and port and enable ping-server

# Troubleshooting
* Make sure you aren't using localhost or an internal ip adress
* Add the spigot server to your server list (Minecraft client) and see if it works
* Go to https://api.minetools.eu/ping/ip/port (replace ip and port). If you get an error that should help you solve the issue. If the website works but the plugin doesn't, either there is a bug in the plugin (unlikely) or you/your host has configured something in a very weird way. I probably can't help you with that.


If something's unclear to you feel free to join the support discord https://discord.gg/fapHz4Z