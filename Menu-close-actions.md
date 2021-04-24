possible close reasons:
- `player` closed by player (e.g. esc key)
- `item` closed by a item click (using `close` action)
- `quit` player left the server

Add to your menu file:
```yaml
on-close:
  - reasons: [player, item]
    actions:
      - message:You closed the menu by clicking on an item or pressing the menu close key
  - reasons: [player]
    actions:
      - message:You closed the menu by pressing the menu close key
```

Now, clicking on an item with `actions: [close]` will send in chat:
```
You closed the menu by clicking on an item or pressing the menu close key
```

And when closing the menu using a keyboard key:
```
You closed the menu by clicking on an item or pressing the menu close key
You closed the menu by pressing the menu close key
```