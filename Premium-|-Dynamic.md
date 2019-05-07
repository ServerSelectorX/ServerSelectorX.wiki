In the premium version, you can change the item based on any placeholder. For example, you can change the item based on the {motd} placeholder, like this:
```
online:
  item: IRON_SWORD
  ..
offline:
  item: WOOD_SWORD
  ..
dynamic:
  'motd:Something':
    item: DIAMOND_SWORD
    ..
```

- When the server motd is "Something" and the server is online, the item will be a diamond sword
- When the server motd is not "Something" and the server is online, the item will be an iron sword
- When the server is offline, the item will be a wooden sword

# Examples
## Making the item red/orange/green depending on the number of players online
This example only works on 1.14 (change the item names if you're using an older version). 
```
dynamic:
  "online:18":
    item: ORANGE_WOOL
    name: 'KitPvP server'
  "online:19":
    item: ORANGE_WOOL
    name: 'KitPvP server'
  "online:20":
    item: RED_WOOL
    name: 'KitPvP server'

online:
  item: GREEN_WOOL
  name: 'KitPvP server'
```
## Changing the item based on game state
In this example the bedwars addon is used. Make sure you install the correct SSX-Connector addon depending on which game plugin you are using. This example only works on 1.14 (change the item names if you're using an older version). 
```
dynamic:

  "bw-state:Waiting":
    item: GREEN_WOOL
    name: 'Bedwars'
    enchanted: true
    lore:
     - 'Click to join!'

  "bw-state:Playing":
    item: RED_WOOL
    name: 'Bedwars'
    lore:
     - 'You can't join right now, a game is in progress'

online: #fallback for when bw-state is neither Waiting nor Playing
  item: GREEN_WOOL
  name: 'Bedwars'
  lore: ['The server is online']

offline:
  item: RED_WOOL
  name: 'Bedwars'
  lore: ['The server is offline']
```