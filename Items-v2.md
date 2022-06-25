This page is for v2. If you are using v3, please see [this wiki page](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Conditional-items) instead.

---

Items sections are universal across the plugin. Whether an item is in the hotbar or in a menu, the configuration is the same. An item section can contain the following options:

| Name | Required? | Default value | Description
| ---- | --------- | ------------- | -----------
| `material` | required | - | [Item name](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Item-names) or [player head](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Player-heads). Prefix with `!` to parse PAPI placeholders: `!%player_item_in_hand%`
| `data` | optional | `0` | Legacy versions only. [Data value](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Item-names#colors).
| `title` | optional | ` ` | Item display name
| `lore` | optional | `[]` | Item description/lore
| `minimessage` | optional | `false` | Use adventure minimessage for title/lore
| `enchanted` | optional | `false` | Add an unbreaking enchantment to the item
| `hide-flags` | optional | `false` | Hide item info such as attack damage and enchantments
| `amount` | optional | `1` | Number of items in the slot. Value 1-64.
| `durability` | optional | - | Durability for damageable items for non-legacy versions only. For legacy versions use `data`.
| `nbt` | optional | - | Custom item NBT, see below for an example

# Examples
Gray stained glass pane with no title or description
```yaml
material: GRAY_STAINED_GLASS_PANE
```
Grass block with custom title and description
```yaml
material: GRASS_BLOCK
title: '&aColored title'
lore:
 - 'Lore with &6colors &rand'
 - 'multiple lines!'
```
Enchanted sword, without showing attack damage
```yaml
material: IRON_SWORD
enchanted: true
hide-flags: true
```
Hide enchantments and unbreakable using NBT (you should just use `hide-flags: true`, this is for example purposes only)
```yaml
material: IRON_SWORD
enchanted: true
nbt: 
  HideFlags: 5
```
