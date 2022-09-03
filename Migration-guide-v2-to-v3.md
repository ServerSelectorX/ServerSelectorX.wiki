## Items

Item files are relatively easy. The first step is to move the action options. Previously, they were global options. Now, they are in the "item" section. In addition, all options in the `give` section have been removed except for `inv-slot` and `permission`.

Before (comments removed):
```yaml
item:
  material: COMPASS
  enchanted: false
  hide-flags: true
  amount: 1
  title: '&7Server Selector'
  lore:
   - '&7Right click this item to select a server'
give:
  join: true
  world-switch: false
  death: true
  clear: false
  inv-slot: 0
  permission: false
  delay: 1
 
actions:
 - 'openmenu:serverselector'
right-click-actions: []
left-click-actions: []

worlds:
 - hub

cooldown: 500
```

After:
```yaml
item:
  material: COMPASS
  title: '&7Server Selector'
  lore:
   - '&7Right click this item to select a server'
  actions:
    - 'openmenu:serverselector' # Open the serverselector.yml menu

# Give the server selector?
give:
  inv-slot: 0

  # If set to true, require permission ssx.item.<name> to receive the item.
  permission: false

# Uncomment to define a world whitelist. Players who are not in one of the worlds defined
# below will not receive the item on join and will not be able to use the item.
#worlds:
# - hub
```

## Menus
Unfortunately, menus have no clear migration path. I would recommend starting by reading [this wiki page](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Conditional-items) describing the new configuration syntax.

Items with no online/offline sections don't require any changes. Online, offline and dynamic sections should be changed using the new conditional format.

### Example: online/offline
Before
```yaml
connector: yourserver
offline:
  [OFFLINE OPTIONS]
online:
  [ONLINE OPTIONS]
```
After
```yaml
server-name: yourserver
[OFFLINE OPTIONS]
conditional:
  - type: server-online
    [ONLINE OPTIONS]
```
