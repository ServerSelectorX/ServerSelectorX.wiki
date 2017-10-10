This page is for 3.3.0

# Why should I enable server pinging?
* It enables {max}, {lore} and {ping} placeholders
* It allows you to change the item depending on server online/offline and motd
<br>But
* It requires some setup
* It is slower (server information will update less frequently)

# Setup guide
1. Make sure the server is accessible from the outside (port forwarded, firewall, etc.)
2. If you do not have a proper firewall setup, you must install the plugin IPWhitelist on all your servers to prevent people from joining the server directly instead of through BungeeCord. If you don't do this, hackers can login with your username and destroy your server.
3. Enter your external IP and port and enable ping-server

# Troubleshooting
Make sure you aren't using localhost or an internal ip adress

Add the spigot server to your server list (Minecraft client) and see if it works