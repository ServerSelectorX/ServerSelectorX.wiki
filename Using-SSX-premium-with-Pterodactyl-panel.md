This guide assumes that you are the panel administrator. If not, contact your server host. After they have given you a port, skip the next paragraph and follow the instructions below to set up SSX.

First, we need to add an extra allocation to all servers with ServerSelectorX installed (usually just your hub server). 
1. Go to the admin control panel
2. Go to Nodes
3. Select your node
4. Go to the Allocation tab.
5. On the right, assign a new allocation with the IP address '0.0.0.0'* and port 9782 (or something else). You can set the alias to "internal", so you know that this port is not accessible externally. (So do not port forward this port!)
6. Still in the admin control panel, go to Servers
7. Select your server
8. Go to the "Build Configuration" tab.
9. In the "Allocation Management" section, where it says "Assign Additional Ports", add the allocation you just created

Now, open ServerSelectorX config.yml or ssx.yml and make sure that the configured port matches the allocation port

You do not need to do special configuration for servers with just SSX-Connector. However, you do need to make sure that it uses the correct IP. Entering `localhost` or `127.0.0.1` will not work. Use `172.18.0.1` (the ip address of the `pterodactyl0` interface).
<br><br><br>
\* if you know what you are doing feel free to set it to the correct interface, but I'm too lazy to look it up right now so 0.0.0.0 will work fine. If your server is exposed to the internet you maybe shouldn't use 0.0.0.0 though (even though ssx is sort of password protected)