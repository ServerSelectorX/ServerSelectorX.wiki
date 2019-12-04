The `actions` option specifies what the plugin should do when a player clicks an item. An action consists of a prefix (e.g. message), a colon (:) then text. Some actions don't have a value, in which case you only put the action without a colon.

## Examples
```yaml
actions: 
 - 'server:prison'
 - 'message:&aThis is a message'
 - 'consolecommand:say {player} clicked on an item'
 - 'close'
 - 'toggleinvis'
```

## List of actions
| Name | Value | Description | Example | 
| ---- | ----- | ----------- | ------- |
close | - | Close the menu | `close`
consolecommand | Command without prefix | Execute a command from the console | `consolecommand:economy deposit {player} 100`
message | Text (colors supported) | Send a chat message | `message:&4Hello`
openmenu | Menu name (file name without extension) | Open a menu | `openmenu:lobbies`
playercommand | Command without prefix | Execute a command as the player | `playercommand:home` 
server | Server name from BungeeCord config | Teleport a player to a server | `server:skywars1`    
teleport | Location `worldname!x!y!z!yaw!pitch` | Teleport player to a location | `teleport:world!0.5!65!0.5!180!0`
togglehideothers | - | Toggle player hider | `togglehideothers`
toggleinvis | - | Toggle invisibility effect | `toggleinvis`
togglespeed | - | Toggle speed effect | `togglespeed`
url | URL | Send clickable message to open URL in browser | `url:https://example.com`

       