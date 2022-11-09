This wiki page is for v2. For v3, please see https://github.com/ServerSelectorX/ServerSelectorX/wiki/Conditional-items

---

Add the 'permission' option to your item, with any permission. 
Copy one of your existing online, offline or dynamic sections, and call it 'no-permission'. When a player clicks on an item when they have no permission, the action(s) will not be executed and the menu will stay open.

For example:
```yaml
  10:
    permission: 'ssx.vip'
    
    online:
      actions: ['server:something']
      material: DIAMOND
      title: 'VIP Server'
      lore:
       - 'Join now!'
    offline:
      material: DIAMOND
      title: 'VIP Server'
      lore:
       - 'The server is offline'
    no-permission:
      material: DIAMOND
      title: 'VIP Server'
      lore:
       - 'You do not have permission to go to the VIP server'
```

If you want to completely hide the item from players without the permission, set the material to NONE:
```yaml
    no-permission:
      material: NONE
```