This page is for v2. If you are using v3, please see [this wiki page](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Conditional-items) instead.

---

There are two types of menu items:
* **Simple**: Items without server status or server placeholders (PlaceholderAPI placeholders do work).
* **Advanced**: Items that are linked to a server, and can change depending on the status of that server. You can use placeholders like player count and the game status of your game plugin.

# Simple
A simple item contains the standard [item options](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Items-v2), as well as a list of [actions](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Actions-v2). For example:
```yaml
2:
  material: GOLD_BLOCK
  title: 'Something'
  actions:
   - close
```
Simple items support [item permissions](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Per-icon-permissions-premium).

# Advanced
Advanced items are divided into sections. The two required sections are `online:` and `offline:`. In addition, for advanced items you need to specify which server to use for placeholders and server status with the `connector` option. For example:
```yaml
2:
  connector: 'kitpvp' # Use server status and placeholders from kitpvp server

  online:
    actions:
     - 'server:kitpvp'
    material: IRON_SWORD
    title: '&aKitPvP Server'

  offline:
    actions: 
     - 'message:&cSorry, you cannot connect to this server at the moment.'
    material: WOODEN_SWORD
    title: '&cKitPvP Server'
```
Advanced items support [item permissions](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Per-icon-permissions-premium) as well as [dynamic sections](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Dynamic-sections-v2).