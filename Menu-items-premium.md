Menu items have a different structure, depending on whether their (first) action is srv or something else.

## Server items
Server items have an online and offline section, like this:
```yml
  10:
    action: 'srv:prison'
    online:
      item: IRON_FENCE
      name: '&7Prison Server'
      lore:
       - '&7Click to Join'
    offline:
      item: WOOL
      data: 14
      name: '&cPrison Server'
      lore:
       - 'The server is offline'
```
## Other items
Other items have no sections, like this:
```yml
  10:
    action: 'srv:prison'
    item: IRON_FENCE
    name: '&7Prison Server'
    lore:
     - '&7Click to Join'
```