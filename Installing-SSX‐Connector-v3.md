The first step is to generate a unique id for your network. You can use any password generator for this. I would recommend generating a 30 characters long alphanumeric password. For example: `WWIPr3BezEjR9TXeKa2agDYOczWHYq` (don't use this one!). The network identifier ensures data sent by SSX-Connector remains private.

ServerSelectorX uses an external server to exchange data. If you have the necessary technical skills, you can [host this external server yourself](https://github.com/ServerSelectorX/PlaceholderServer/), but there's not really an advantage in doing so.

## SSX-Connector setup

SSX-Connector should be installed on all servers that you want to add in your server selector menu (usually all servers).

1. Install the plugin in the `plugins` folder.
2. If you've upgraded from a previous version, first delete the `SSX-Connector` folder.
3. (Re)start your server.
4. Edit `plugins/SSX-Connector/config.yml`
  1. Set `network-id` to the previously generated network id.
  2. Set `server-name` to the name of the server you've just installed SSX-Connector on, exactly as specified in your BungeeCord configuration. TIP: run `/glist` in game to check server names.
5. Run /ssxc reload
6. Wait 10 seconds
7. Run /ssxc status. You should see something like:
   ```
   https://ssx1.rslot.nl: working (2799ms ago)
   https://ssx2.kwiknet.nl: working (2798ms ago)
   ```
   It is not a problem if some servers are down, as long as one is working. It can happen that a server goes down temporarily.

## ServerSelectorX setup

ServerSelectorX should be installed for your lobby servers. It can also be installed on other servers, if you want to have menus there.

1. If you have upgraded from a previous version, delete `plugins/ServerSelectorX/config/api.yml`
2. Edit `plugins/ServerSelectorX/config/server.yml`. Set `network-id` to your generated network id.
3. Run `/ssx reload`
4. Wait 10 seconds
5. Run `/ssx status`. You should see something like:
   ```
   https://ssx1.rslot.nl SUCCESS

   myserver1: max, online, version
   myserver2: max, online, version
   ```

## Installing addons for more placeholders
Addons provide more placeholders, mainly placeholders from other plugins. You should only install addons you'll actually use and remove addons if you no longer use them, to reduce performance impact. Addons do not work on Sponge, only on Spigot.

1. Download the [latest addons archive](https://github.com/ServerSelectorX/Connector-Addons/archive/v3.zip)
2. Addons consist of a `.class` file and optionally a `.yml` file. You can ignore any other files, unless you know what they are for and need them. The `README.md` file contains information on how to write an addon.
3. Look through the list of addons to see if you want to install any on your server. For those addons, drag the `.class` file, and `.yml` file if they have one, to the `plugins/SSX-Connector/addons` folder. Again, make sure to only install addons you actually need. **Do not simply copy the entire directory contents**.
4. Run `/ssxc reload`
5. Use `/ssxc addons` to check if the addons were installed successfully. Use `/ssxc placeholders <addon>` to see which placeholders the addon has added.
6. Change configuration files for addons to your liking, and use `/ssxc reload` to reload.