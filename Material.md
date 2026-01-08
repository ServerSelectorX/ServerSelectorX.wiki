This page is for the premium version only.

## Item names

For normal items, set `material` name to a Bukkit material name.

```yaml
material: 'GRASS_BLOCK'
```

Material names: [1.13](https://helpch.at/docs/1.13/org/bukkit/Material.html) [1.14](https://helpch.at/docs/1.14/org/bukkit/Material.html) [1.15](https://helpch.at/docs/1.15/org/bukkit/Material.html) [1.16](https://helpch.at/docs/1.16.4/org/bukkit/Material.html) [1.17](https://helpch.at/docs/1.17.1/org/bukkit/Material.html) [1.18](https://helpch.at/docs/1.18/org/bukkit/Material.html) [1.19](https://helpch.at/docs/1.19/org/bukkit/Material.html) [1.20](https://helpch.at/docs/1.20/org/bukkit/Material.html) [1.21](https://helpch.at/docs/1.21/org/bukkit/Material.html) [latest](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)

## Item names in versions below 1.13
Material names: [1.7.10](https://helpch.at/docs/1.7.10/org/bukkit/Material.html) [1.8](https://helpch.at/docs/1.8/org/bukkit/Material.html) [1.9](https://helpch.at/docs/1.9/org/bukkit/Material.html) [1.10](https://helpch.at/docs/1.10/org/bukkit/Material.html) [1.11](https://helpch.at/docs/1.11/org/bukkit/Material.html) [1.12](https://helpch.at/docs/1.12/org/bukkit/Material.html)

To use colored items in legacy versions, use data values. You can find these data values in-game in the creative menu with advanced tooltips enabled (`F3`+`H`).
```yaml
item: STAINED_GLASS_PANE
data: 11 # blue
```

Also note that some materials have unexpected names names in legacy versions. A few examples: `WATCH`, `WORKBENCH`, `SULPHUR` (gunpowder), `INK_SACK` (all dyes), `SPADE` (shovel), `EXPLOSIVE_MINECART`, `HUGE_MUSHROOM_*` (mushroom blocks), `LOG_2` (acacia, dark oak logs)

## Player heads

Set `material` to one of the following:

* `head:self` or `head:auto` for player's own head
* `head:texture:<base64 texture value>` for head with custom texture
* `head:url:<mojang texture url>` for head with custom texture
* `head:uuid:<player uuid>` for player head by uuid, corresponding head texture is retrieved from Mojang API
* `head:arc-hdb:<name>` for a head from Arcaniax' head database plugin (paid)
* `head:silent-hdb:<name>` for a head from TheSilentPro's head database plugin (free)

Examples:
```yaml
material: 'head:self'
material: 'head:uuid:09948878-fe20-44e3-a072-42c39869dd1f'
material: 'head:texture:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMjUyMDhhMDI1OGIxZWIxYTg2MDIxMjMzNDhjMjRjNWZjNjUzZDg0Njg1MjEzY2RkMzRjNjc5NTM1NDJkMGQ5MiJ9fX0='
```

Player heads in SSX versions before 3.1.0: https://github.com/ServerSelectorX/ServerSelectorX/wiki/Player-heads-premium-version

## Nothing
The material can be set to "AIR" or "NONE" to not show any item at all.

## Placeholder items

Prefix the item name with ! to parse PAPI placeholders.
```yaml
material: '!%player_item_in_hand%'
```
It is recommended to specify a fallback material:
```yaml
material: '!%player_item_in_hand%|STONE'
```

## Multiple materials

You can specify multiple materials. SSX will choose the first one that is available on your server version. This is useful if you want to use the same config file for old and new Minecraft versions.

```yaml
material: 'DIAMOND_SWORD|DIAMOND_SWORD'
```