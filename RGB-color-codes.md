In the premium version, you can use RGB color codes in newer Minecraft versions using [Adventure MiniMessage](https://webui.advntr.dev/).

## Item name and lore
Add `minimessage: true` to enable minimessage for item names and lores. For example:
```yaml
minimessage: true
title: '<color:#91ff59>Bedwars</color>'
lore: 
 - '<gradient:#5e4fa2:#f79459>Gradients are possible too!</gradient>'
```

## Chat messages
Use the `advmessage` action instead of the `message` action.

## Menu title (3.1.3+)
Set `title-minimessage` to `true`:
```yaml
title-minimessage: true
title: '<red>Server Selector'
```