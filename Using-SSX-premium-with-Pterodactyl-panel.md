This guide assumes that you are the panel administrator. If not, contact your server host. After they have given you a port, skip the next paragraph and follow the instructions below to set up SSX.

First, we need to add an extra allocation to all servers with ServerSelectorX installed (usually just your hub server). 
1. Go to the admin control panel
2. Go to Nodes
3. Select your node
4. Go to the Allocation tab.
5. On the right, assign a new allocation with the IP address `127.0.0.1` and port 9782 (or something else). You can set the alias to "internal", so you know that this port is not accessible externally. (So do not port forward this port!)
6. Still in the admin control panel, go to Servers
7. Select the server with ServerSelectorX (usually the hub server)
8. Go to the "Build Configuration" tab.
9. In the "Allocation Management" section, where it says "Assign Additional Ports", add the allocation you just created

Now, open ServerSelectorX config.yml or ssx.yml and make sure that the configured port matches the allocation port

In SSX-Connector, use the IP address of the `pterodacyl0` interface. (Usually `172.18.0.1`). 

# Troubleshooting
* **Did you enter `127.0.0.1` for the allocation and `172.18.0.1` in the config? (127 =/= 172!)**
* Did you enter the same port in the allocation and the config files for ServerSelectorX and ServerSelectorX-Connector?
* Are all servers on the same machine? If not, these instructions will not work for you.
* Is the allocation assigned to the server with ServerSelectorX?
* Is the port not used anywhere else?
* Is the allocation set as secondary? The primary port is what the Minecraft server runs on.
* As a last resort, you can try 0.0.0.0 for the allocation and your external/internal IP in the config. This is not very secure, SSX communication is unencrypted.
* Is your `pterodactyl0` interface using a network different from `172.18.0.0/24`?