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