This option was removed in version 3.4.0. If you need it on 1.14, buy the premium version.

You can change the item depending on server MOTD by using the dynamic section like this:
```
    online:
      ...
    offline:
      ...
    dynamic:
      "MOTD example":
        item: IRON_SWORD
        data: 0
        enchanted: false
        name: '&cKitPvP Server'
        lore:
         - The game has not started
      "Other motd":
        item: WOOD_SWORD
        data: 0
        enchanted: false
        name: '&cKitPvP Server'
        lore:
         - The game is in progress
```
If the MOTD is `MOTD example` the item will be an iron sword. If the MOTD is `Other motd`, it will be a wooden sword. Otherwise, it will use the item in the online section. If the server is offline it will use the item in the offline section.

The premium version allows you to change the item depending on many different things such as whether the server is whitelisted or not.