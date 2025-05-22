# Effect names
[1.7](https://helpch.at/docs/1.7.10/org/bukkit/potion/PotionEffectType.html)
[1.8](https://helpch.at/docs/1.8.8/org/bukkit/potion/PotionEffectType.html)
[1.9](https://helpch.at/docs/1.9.4/org/bukkit/potion/PotionEffectType.html)
[1.10](https://helpch.at/docs/1.10.2/org/bukkit/potion/PotionEffectType.html)
[1.11](https://helpch.at/docs/1.11.2/org/bukkit/potion/PotionEffectType.html)
[1.12](https://helpch.at/docs/1.12.2/org/bukkit/potion/PotionEffectType.html)
[1.13](https://helpch.at/docs/1.13.2/org/bukkit/potion/PotionEffectType.html)
[1.14](https://helpch.at/docs/1.14/org/bukkit/potion/PotionEffectType.html)
[1.15](https://helpch.at/docs/1.15/org/bukkit/potion/PotionEffectType.html)
[1.16](https://helpch.at/docs/1.16.5/org/bukkit/potion/PotionEffectType.html)
[1.17](https://helpch.at/docs/1.17.1/org/bukkit/potion/PotionEffectType.html)
[1.18](https://helpch.at/docs/1.18/org/bukkit/potion/PotionEffectType.html)
[1.19](https://helpch.at/docs/1.19/org/bukkit/potion/PotionEffectType.html)
[1.20](https://helpch.at/docs/1.20/org/bukkit/potion/PotionEffectType.html)
[1.21](https://helpch.at/docs/1.21/org/bukkit/potion/PotionEffectType.html)
[latest](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html)

# Configuration
In the `effects` section, list all effects that you want to be available to ServerSelectorX. All effects have to be listed here, regardless of whether players need to get the effect on join or not. Effects listed here can be given on join and using the `toggleeffect` action.

For effect names, see the link above corresponding to your Minecraft version. For example, to add speed III and jump boost I in 1.14, we put
```yaml
effects:
  SPEED: 2
  JUMP: 0
```

## On join
To give players effects on join, list them in the `join` list. In this list, you can add any effects that have been declared in the section above. Expanding on or previous example, we can now add
```yaml
join:
 - SPEED
```
to the config which will give players speed III on join. Note that they won't get jump boost on join, but jump boosts is available to the `toggleeffect` action

## show-particles
On 1.8+, particles can be disabled completely. This is the default. On 1.7.10, this is not supported. If you're using this on 1.7, set `show-particles` to true. It will show particles, but more transparent, like particles from beacon effects.
