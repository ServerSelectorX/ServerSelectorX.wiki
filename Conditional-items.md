This page is for v3. If you are using v2, please see [this wiki page](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Menu-items-v2) instead.

---

Whether you are configuring a hotbar item or an item in the menu, the configuration is the same.

## Examples (click to expand)

<details>
<summary>Change item when server is online</summary>

```yaml
1:
  # --- common options are set here
  
  # Use placeholders from the 'survival' server
  server-name: survival
  # Set item type
  material: GRASS_BLOCK
  # Set item title to 'Survival' in red color
  title: '&cSurvival'
  # Set item description
  lore:  
    - "This is a server where you can play Minecraft in the 'survival' game mode."
    - "The server is offline."
  # Configure what happens when the item is clicked
  actions:
    - 'message:Sorry, the server is offline'
  
  # --- in a conditional section, you can overwrite options that are set above
  conditional:
    # First condition - check whether the server is online (this uses the server-name option we defined above)
    - type: server-online
      # Server is online, change title to green
      title: '&aSurvival'
      # Override lore
      lore:
        - "This is a server where you can play Minecraft in the 'survival' game mode."
        - "The server is online, there are {online} others playing."
      # Configure what happens when the item is clicked
      actions:
        - 'message:Sending you to the survival server...'
        - 'server:survival'
        - 'close'
```
</details>

<details>
<summary>Change item when server is full</summary>

```yaml
item:
  # --- common options are set here
  
  # Use placeholders from the 'survival' server
  server-name: survival
  # Set item type
  material: GRASS_BLOCK
  # Set item title to 'Survival' in green color
  title: '&aSurvival'
  # Set item description
  lore:
    - "This is a server where you can play Minecraft in the 'survival' game mode."
    - "Click this item to join."
  # Configure what happens when the item is clicked
  actions:
    - 'message:Sending you to the survival server...'
    - 'server:survival'
    - 'close'
  
  # --- in a conditional section, you can overwrite options that are set above
  conditional:
    # First condition - check whether the server is online (this uses the server-name option we defined above)
    - type: server-online
      # Invert the condition, so this will match when the server is NOT online
      invert-condition: true
      # Change the item name to a red color
      title: '&cSurvival'
      # Change what happens when the item is clicked
      actions:
        - 'message:Sorry, the server is offline'

    # Next condition - check whether the server is full
    - type: server-placeholder
      # We want to check the "online" placeholder
      placeholder-name: online
      # Are there more than 50 players online?
      placeholder-value: '50'
      placeholder-comparison: more
      # Don't let the player join
      actions:
        - 'message:Sorry, the server is full'
```
</details>

<details>
<summary>Require server to be online, and player to have a permission</summary>

```yaml
1:
  # Use placeholders and online status from the 'survival' server
  server-name: survival
  # Set item type
  material: GRASS_BLOCK
  # Set item title to 'Survival' in green color
  title: '&aSurvival'
  # Set item description
  lore:
    - "This is a server where you can play Minecraft in the 'survival' game mode."
    - "The server is online, there are {online} others playing."
  # Configure what happens when the item is clicked
  actions:
    - 'message:Sending you to the survival server...'
    - 'server:survival'
    - 'close'
  
  # --- in a conditional section, you can overwrite options that are set above
  conditional:
    # First condition - change item if server is offline
    - type: server-online
      invert-condition: true
      title: '&cSurvival' # Red color
      lore:
        - 'The server is offline.'

    # Second condition - change item if player does not have permission
    - type: has-permission
      invert-condition: true
      permission: 'ssx.example'
      title: '&cSurvival' # Red color
      lore:
        - 'You do not have permission to join this server'
      actions: [] # No actions, to prevent player from joining the server
```
</details>

<details>
<summary>Server whitelist</summary>

```yaml
item:
  # --- common options are set here
  
  # Use placeholders from the 'survival' server
  server-name: survival
  # Set item type
  material: GRASS_BLOCK
  # Set item title to 'Survival' in green color
  title: '&aSurvival'
  # Set item description
  lore:
    - "This is a server where you can play Minecraft in the 'survival' game mode."
    - "Click this item to join."
  # Configure what happens when the item is clicked
  actions:
    - 'server:survival'
    - 'close'
  
  # --- in a conditional section, you can overwrite options that are set above
  conditional:
    # First condition - check whether the server is online (this uses the server-name option we defined above)
    - type: server-online
      # Invert the condition, so this will match when the server is NOT online
      invert-condition: true
      # Change the item name to a red color
      title: '&cSurvival'
      # Change what happens when the item is clicked
      actions:
        - 'message:Sorry, the server is offline'

    # Next condition - check whether the server is whitelisted
    - type: server-placeholder
      # We want to check the "whitelist" placeholder
      # Note that it is only available after installing the Whitelist addon for SSX-Connector
      # https://github.com/ServerSelectorX/ServerSelectorX/wiki/Installing-SSX-Connector#installing-addons-for-more-placeholders
      placeholder-name: whitelist
      placeholder-value: 'true'
      # Don't let the player join
      actions:
        - 'message:Sorry, the server is in maintenance mode'
```
</details>

<details>
<summary>Shop example by Swirren</summary>

```yaml
  1:
    actions:
     - 'consolecommand:eco take {player} 50'
     - 'consolecommand:minecraft:clear {player} minecraft:redstone 2'
     - 'consolecommand:minecraft:clear {player} minecraft:copper_ingot 1'
     - 'playercommand:am get ENERGY_POLE'
     - 'consolecommand:playsound minecraft:entity.experience_orb.pickup master {player} ~ ~ ~ 50 0.6'
     - 'close'
    conditional:
     - type: papi
       placeholder-name: vault_eco_balance_fixed
       placeholder-value: 50.0
       placeholder-comparison: less
       actions:
         - 'message:&c&lYou don''t have enough money!'
         - 'close'
     - type: papi
       placeholder-name: checkitem_amount_mat:REDSTONE
       placeholder-value: 2
       placeholder-comparison: less
       actions:
         - 'message:&c&lYou don''t have the required items!'
         - 'close'
     - type: papi
       placeholder-name: checkitem_amount_mat:COPPER_INGOT
       placeholder-value: 1
       placeholder-comparison: less
       actions:
         - 'message:&c&lYou don''t have the required items!'
         - 'close'
    material: SPRUCE_FENCE
    title: '&eBuy &fEnergy Pole'
    lore:
     - '&7Use this item to distribute power.'
     - '&7If you need power over long'
     - '&7distances, this will carry it'
     - '&7to other machines.'
     - ''
     - '&7Price: &e$50'
     - '&7Materials: &a2 Redstone Dust'
     - '             &a1 Copper Ingot'
```
</details>

## Item options
| Name | Required? | Default value | Description
| ---- | --------- | ------------- | -----------
| `material` | required | - | A [material](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Material), or `NONE`
| `title` | optional | a space | Item display name
| `lore` | optional | `[]` | Item description/lore
| `minimessage` | optional | `false` | Use [Adventure MiniMessage](https://webui.adventure.kyori.net/) for title/lore
| `enchanted` | optional | `false` | Add an unbreaking enchantment to the item
| `hide-flags` | optional | `true` | Hide item info such as attack damage and enchantments
| `amount` | optional | `1` | Number of items in the slot. Value 1-64.
| `amount-online` (v3.1.2+) | optional | `false` | When `true`, the item count is set to the number of online players, i.e. the value of the `{online}` placeholder. The item count is set to 1 if no players are online, or if more than 64 players are online.
| `durability` | optional | - | Item durability. Can also be used to set [item variant for legacy versions](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Item-names#colors-in-113=).
| `model-data` (v3.1.6+) | optional | - | Custom model data (integer). Only for 1.20+, in older versions you should set this via custom NBT.
| `nbt` | optional | - | Custom item NBT (see "Custom item NBT" section below)

## Conditions

Conditional sections can change the item depending on a condition. Conditions are evaluated from top to bottom, the first one that matches is used. They can be used like "if statements" in programming.

Every condition has two base options:

* `type` Condition type, see below
* `invert-condition` Set to `true` to invert the condition check

For an example, see the "Examples" section at the top of this wiki page.

### Condition types

#### `current-server`

Checks whether `server-name` for this item is equal to `server-name` in misc.yml. This means all your (hub) servers can use the same menu/item configuration files.

#### `has-effect`

Checks whether the player has a potion effect.
- `effect-type` - The [potion effect type](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Effects) you want to check for.
- `effect-minimum-strength` (optional) - The minimum potion effect strength that is required for the condition to pass. Available since version 3.1.1.

#### `has-hidden-others` (v3.1.1+)

Check whether the player has hidden other players, using the `togglehideothers` action.

#### `in-world` (v3.0.1+)

Checks whether the player is in a specific world, or in one of multiple worlds. Set one of the following options:
- `world` - a single world name
- `worlds` - a list of world names
- `world-regex` - a regular expression to match world names

Examples:

```yaml
conditional:
  - type: in-world
    worlds: [hub-1, hub-2, hub-3]
    actions: ['message:You cannot use this item in hub']
```

```yaml
conditional:
  - type: in-world
    world-regex: 'hub-\d+' # match 'hub-' + one or more digits
    actions: ['message:You cannot use this item in hub']
```

#### `papi`

Checks for the value of a PlaceholderAPI placeholder. Options:
- `placeholder-name` - The name of the placeholder to check, without percentage symbols
- `placeholder-value` - The value that this placeholder should have
- `placeholder-comparison` (optional) - The comparison mode to use, can be `equals` (default), `less`, or `more`

#### `permission`

Checks whether the player has a permission, configured using the `permission` option. Note that you can check if the player does *not* have permission by setting `invert-condition: true`.

```yaml
conditional:
  - type: permission
    permission: 'example.permission.node'
    invert-condition: true
    actions: ['message:You do not have permission to use this item']
```

#### `server-online`

Checks whether the server (as specified using the `server-name` option) is online. Note that you can check if the server is *offline* by setting `invert-condition: true`.

#### `server-placeholder`

Checks the value of a server placeholder, sent using SSX-Connector. Options:
- `server-name` - The server to use for placeholders 
- `placeholder-name` - The name of the placeholder to check, without braces
- `placeholder-value` - The value that this placeholder should have (must be a string - add quotes!)
- `placeholder-comparison` (optional) - The comparison mode to use, can be `equals` (default), `less`, or `more`

#### `open-menu`
Check whether the player has an open menu. Use this for a hotbar item to change it when the menu is open.

## Notes regarding items in menus
Every item is in a section corresponding to its [position in a menu](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Slot-numbers). For example:
```yaml
menu:
  # This item will appear in the eighth column of the first row
  7:
    material: STONE
    # other item options here

  # This item will appear in the second column of the third row
  19:
    material: STONE
    # other item options here

  # You can specify multiple slot numbers at once
  '10,12,14':
    material: GLASS_PANE
 
  # Or use 'fill' to fill all remaining empty slots
  fill:
    material: GLASS_PANE
    fill-skip: [3, 4, 5]  # Optionally specify a list of slots to not fill
```

## Custom item NBT

You can add custom NBT to an item to modify items in ways not natively supported by ServerSelectorX. For example:
```yaml
material: POTION
nbt: '{Potion:"minecraft:long_swiftness"}'
```

There are various online tools to generate NBT, a few examples:
* Potions: https://minecraft.tools/en/potion.php
* Banners: https://www.digminecraft.com/generators/give_banner.php