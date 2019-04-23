## Items do nothing when clicked and can be dragged out of the inventory
* If you're using the free version, update to 3.3.0+
* Check that you do not have multiple menus with the same title
* Restart your server
* Remove all other plugins, and then add them back in one by one until the issue is back.
## The menu does not open
This is caused by a configuration error. You should probably contact support, since it can be hard to track down the issue yourself. A few tips:
* If you see `Caused by: java.lang.IllegalArgumentException: No enum constant org.bukkit.Material.SOMETHING` you have entered an invalid item name.
* Check for invalid indentation and missing online/offline sections. If you're using the premium version, see [Menu items (premium)](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Menu-items-premium)
## After setting ping-server to true, the server is always offline
Make sure you have set up [server pinging](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Free-%7C-Server-Pinging) correctly
