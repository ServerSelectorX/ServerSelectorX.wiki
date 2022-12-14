## ServerSelectorX 3.1.0+

Set `material` to one of the following:

* `head:self` or `head:auto` for player's own head
* `head:texture:<base64 texture value>` for head with custom texture
* `head:uuid:<player uuid>` for player head by uuid, corresponding head texture is retrieved from Mojang API
* `head:arc-hdb:<name>` for a head from Arcaniax' head database plugin (paid)
* `head:silent-hdb:<name>` for a head from TheSilentPro's head database plugin (free)

Examples:
```yaml
material: 'head:self'
material: 'head:uuid:09948878-fe20-44e3-a072-42c39869dd1f'
material: 'head:texture:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMjUyMDhhMDI1OGIxZWIxYTg2MDIxMjMzNDhjMjRjNWZjNjUzZDg0Njg1MjEzY2RkMzRjNjc5NTM1NDJkMGQ5MiJ9fX0='
```


## Older versions

<details>
<summary>Click to show</summary>

### Player opening the menu
```yaml
material: 'head:auto'
```

### Other player

All Minecraft versions use UUIDs.
```yaml
material: 'head:09948878-fe20-44e3-a072-42c39869dd1f'
```

If you don't know the UUID, look it up on [mcuuid.net](https://mcuuid.net). Make sure you use the UUID with dashes.

### Custom texture
To get a texture from an existing player, go to https://sessionserver.mojang.com/session/minecraft/profile/09948878-fe20-44e3-a072-42c39869dd1f (replace the UUID with [your own UUID](https://mcuuid.net/)) and copy the texture value
```yaml
material: 'head:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMjUyMDhhMDI1OGIxZWIxYTg2MDIxMjMzNDhjMjRjNWZjNjUzZDg0Njg1MjEzY2RkMzRjNjc5NTM1NDJkMGQ5MiJ9fX0='
```

### Head database (Arcaniax)
```yaml
material: 'hdb:enter_hdb_id_here'
```
</details>