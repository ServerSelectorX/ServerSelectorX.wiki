SSX-Connector for Sponge is mostly the same as SSX-Connector for Spigot. Here's a few things you should now:
* SSX-Connector for Sponge does not support addons
* SSX-Connector for Sponge only reports server status, and the two placeholders {online} and {offline}
* SSX-Connector for Sponge is only supported on Sponge with api version 7.1.0, which is what SpongeForge 1.12.2 and SpongeVanilla 1.12.2 use. For more information, see the [Sponge API versions wiki page](https://docs.spongepowered.org/stable/en/plugin/api-versions.html). It may work on other versions, but it's not guaranteed.
* For setting up the plugin, you should follow the [SSX-Connector for Spigot installation guide](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Premium-%7C-Installing-SSX-Connector)
* The configuration is the same, but it will look different since Spigot uses YAML and Sponge uses HOCON