This wiki page is for premium 2.0.0-rc4(-legacy) and 2.0.0-beta(-legacy)

Add the 'permission' option to your item, with any permission. 
Copy one of your existing online, offline or dynamic sections, and call it 'no-permission'. When a player clicks on an item when they have no permission, the action(s) will not be executed and the menu will stay open.

For example:
```yaml
  10:
    permission: 'ssx.vip'
    action: 'srv:vipserver'
    
    online:
      item: DIAMOND
      name: 'VIP Server'
      lore:
       - 'Join now!'
    offline:
      item: DIAMOND
      name: 'VIP Server'
      lore:
       - 'The server is offline'
    no-permission:
      item: DIAMOND
      name: 'VIP Server'
      lore:
       - 'You do not have permission to go to the VIP server'
```

If you want to completely hide the item from players without the permission, set the item to NONE:
```yaml
    no-permission:
      item: NONE
```