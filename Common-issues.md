## Items do nothing when clicked and can be dragged out of the inventory
* If you're using the free version, update to 3.3.0+
* Check that you do not have multiple menus with the same title
* Restart your server
* Remove all other plugins, and then add them back in one by one until the issue is back.
## The menu does not open
This is caused by a configuration error. You should probably contact support, since it can be hard to track down the issue yourself. A few tips:
* If you see `Caused by: java.lang.IllegalArgumentException: No enum constant org.bukkit.Material.SOMETHING` you have entered an invalid item name. See [item names](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Item-names)
* Check for invalid indentation and missing online/offline sections. See [Menu items (premium)](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Menu-items-premium) and [Menu items (free)](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Free-%7C-Items-in-the-server-selector)
* If you are using a command to open the menu, remember that you need to fully restart the server (instead of using /ssx reload) after changing commands.
* You cannot set an item to AIR. If you are using Premium v2.0.0+, use `item: NONE` to hide the item.
* If you see `java.lang.ArrayIndexOutOfBoundsException` in the console, check that the number of rows of your menu is high enough to fit all items.
## After setting ping-server to true, the server is always offline
Make sure you have set up [server pinging](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Free-%7C-Server-Pinging) correctly
## SSL error in the free version
`
javax.net.ssl.SSLHandshakeException: sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
`
and/or
`
sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
`
You are using an old version of java. Update to the latest version of java 7 or 8. (At least java 7u111 or java 8u101). If you use shared hosting (control panel only) please forward this to your host.