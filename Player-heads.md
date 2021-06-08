## Player opening the menu
```yaml
material: 'head:auto' # premium
item: 'head:auto' # free
```

## Other player

### Premium version

### Free version


Note: These heads may load slow. If you are using the premium version I recommend using a custom texture instead.

Legacy version (<1.13):
Use a player name
```yaml
material: 'head:Derkades' # premium
item: 'head:Derkades' # free
material: 'head:09948878-fe20-44e3-a072-42c39869dd1f' # premium
item: 'head:09948878-fe20-44e3-a072-42c39869dd1f' # free
```
Non-legacy version (1.13+):
Use a player UUID
```yaml

```
If you don't know the UUID, look it up on [mcuuid.net](https://mcuuid.net). Make sure you use the UUID with dashes.

# Custom texture (premium)
To get a texture from an existing player, go to https://sessionserver.mojang.com/session/minecraft/profile/09948878-fe20-44e3-a072-42c39869dd1f (replace the UUID with [your own UUID](https://mcuuid.net/)) and copy the texture value
```yaml
material: 'head:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMjUyMDhhMDI1OGIxZWIxYTg2MDIxMjMzNDhjMjRjNWZjNjUzZDg0Njg1MjEzY2RkMzRjNjc5NTM1NDJkMGQ5MiJ9fX0='
```

# Head database (premium)
```yaml
material: 'hdb:enter_hdb_id_here'
```