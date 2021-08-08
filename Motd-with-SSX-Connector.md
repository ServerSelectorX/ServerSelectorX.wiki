Many plugins use the motd to display game status. You want to display game status in your menu, so you want a `{motd}` placeholder. It exists (if you [install the addon](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Installing-SSX-Connector#installing-addons-for-more-placeholders)), you can try it, but it probably won't work (instead it will display the motd from server.properties).

Most plugins don't actually set the MOTD, they just "inject" their own MOTD when the server is pinged. SSX-Connector doesn't ping the servers, so if SSX-Connector tries to get the MOTD if would show the MOTD from server.properties.

There are two alternatives:
* If your game plugin supports PlaceholderAPI, [install the PlaceholderAPI addon](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Installing-SSX-Connector#installing-addons-for-more-placeholders) on SSX-Connector and configure it to send the PlaceholderAPI placeholder from your plugin as an SSX placeholder to hub.
* Use an SSX-Connector addon made for your plugin. If one is not available, you can [make one](https://github.com/ServerSelectorX/Connector-Addons/blob/v2/README.md#how-to-write-an-addon) or request one to be made.