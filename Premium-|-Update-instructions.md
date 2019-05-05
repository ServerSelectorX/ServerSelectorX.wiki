If you update multiple versions, follow all instructions in order. For example, from SSX 1.1.0 to 1.3.0, do 1.1.0 to 1.2.0 first, then 1.2.0 to 1.3.0.

# SSX-Connector
## 1.2.1 to 1.3.0
Remove PlayerCount addon
## 1.2.0 to 1.2.1
Delete config.yml if you want the new options, otherwise just replace the jar.
## 1.0.x/1.1.x to 1.2.0
Update addons and delete config.yml
# ServerSelectorX
## 1.4.4 to 2.0.0-rc1
Delete everything except `servers.yml`. Sorry :(
## 1.4.0 to 1.4.1, 1.4.1 to 1.4.2, 1.4.2 to 1.4.3, 1.4.3 to 1.4.4
Nothing!
## 1.3.0 to 1.4.0
Delete config.yml
## 1.2.0 to 1.3.0
1. Stop your server
2. Replace `ServerSelectorX-Premium-1.2.0.jar` with `ServerSelectorX-Premium-1.3.0.jar`
3. If you want to use the new options, delete config.yml. If you don't need the new options you can keep your config.
4. Restart your server. You will notice that ServerSelectorX is red in /plugins
5. Enter your discord username in `/plugins/ServerSelectorX/discord_name.txt`
6. /reload
## 1.1.0 to 1.2.0
1. Stop all servers
2. Go to your hub files and put in the new jar
3. Go to the ServerSelectorX folder in your hub and delete config.yml (if want to manually convert your config.yml so you don't have to delete it contact me) and pingers.yml
4. Start your lobby
5. Open Hub/plugins/ServerSelectorX/servers.yml and generate a key for every spigot server. You don't have to use the provided website, but it is an easy way to get very secure passwords. You have to use a different key for every server and you must use the server name as in BungeeCord (use /glist in game to see a list of server names).
If you need to use a different port for the connector plugin, open config.yml and set one.
6. Do /ssx reload in your lobby console

Now for all servers do this:
1. Install the new version of the connector plugin (remember: stop servers first). Do not start the server again after installing.
2. Go to the ServerSelectorX-Connector folder and delete config.yml. You can leave the addons in there.
3. Start the server
4. Edit config.yml and enter the ip of your hub server and the key for this server. If you have changed the port in step 5 make sure to change it here as well.
5. /ssxc reload

You should no longer see errors in the server console. The hub console should now be full of spam. Turn this off in config.yml