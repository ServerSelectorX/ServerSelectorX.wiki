This page is for v2 only. For v3, see https://github.com/ServerSelectorX/ServerSelectorX/wiki/Conditional-items instead

You can change the item based on any placeholder. For example, you can change the item based on the {motd} placeholder, like this:
```yaml
online:
  material: IRON_SWORD
  ..
offline:
  material: WOODEN_SWORD
  ..
dynamic:
  'motd:Example text':
    material: DIAMOND_SWORD
    ..
```
* Diamond sword if the server is online and whitelisted (placeholder `whitelist` is equal to `true`)
* Iron sword if the server is online and not whitelisted (placeholder `whitelist` is not equal to `true`)
* Wooden sword if the server is offline

# Player specific placeholders
Player specific placeholders are placeholders that have a different value for each player. Global placeholders are the same for every player. Dynamic works for both:
```yaml
"whitelist:true": # If the global placeholder {whitelist} is true
  material: STONE
  name: "Whitelist is on!"

"player-whitelisted:true": # If the player-specific placeholder {player-whitelisted} is true
  material: STONE
  name: "You are whitelisted!"
```

If you are missing placeholders, install the appropriate [SSX-Connector addons](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Installing-SSX-Connector#installing-addons-for-more-placeholders).

# Comparing numbers
When the placeholder values are numbers you can use different comparison modes `more`, `less`, `equals` (default). For example, to change the wool color based on the number of players online:
```yaml
dynamic:

  "online:18":
    mode: more # Change item to red wool if there are more than 18 players online
    material: RED_WOOL
    name: 'KitPvP server'

  "online:15":
    mode: more # Change item to orange wool if there are more than 15 players online
    material: ORANGE_WOOL
    name: 'KitPvP server'

online:
  material: GREEN_WOOL
  name: 'KitPvP server'

offline:
  material: RED_WOOL
```

# Bedwars game state example
In this example the bedwars addon is used. Make sure you install the correct SSX-Connector addon depending on which game plugin you are using. This example only works on 1.13+ (change the item names if you're using an older version). 
```yaml
dynamic:
  "bw-state:Waiting":
    material: GREEN_WOOL
    name: 'Bedwars'
    enchanted: true
    lore: ['Click to join!']

  "bw-state:Playing":
    material: RED_WOOL
    name: 'Bedwars'
    lore: ['You can't join right now, a game is in progress']

online: # fallback for when bw-state is neither Waiting nor Playing
  material: GREEN_WOOL
  name: 'Bedwars'
  lore: ['The server is online']

offline:
  material: RED_WOOL
  name: 'Bedwars'
  lore: ['The server is offline']
```