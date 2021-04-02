possible close reasons:
- `player` closed by player (e.g. esc key)
- `item` closed by a item click (using `close` action)
- `quit` player left the server

Add to your menu file:
```yaml
on-close:
  - reasons: [player, item]
    actions:
      - message:example
  - reasons: [player]
    actions:
      - message:example
```