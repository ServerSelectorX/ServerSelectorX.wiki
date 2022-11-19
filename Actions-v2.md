This page is for the premium version! The free wiki page is [here](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Actions).

The `actions` option specifies what the plugin should do when a player clicks an item. An action consists of an action type (e.g. `server`), a colon (:) then text. Some actions don't have a value, in which case you only put the action without a colon.

## Examples
```yaml
actions: 
 - 'server:prison'
 - 'message:&aThis is a message'
 - 'consolecommand:say {player} clicked on an item'
 - 'close'
 - 'togglehideothers'
```

## List of actions
| Name | Value | Description | Example | 
| ---- | ----- | ----------- | ------- |
addeffect | `name:amplifier[:duration]` | Add potion effect to player | `addeffect:SPEED:1` or `addeffect:JUMP:1:60`
advmessage | Adventure [MiniMessage](https://docs.adventure.kyori.net/minimessage.html#the-components) | Send advanced messages using the Adventure text library (SSX v2.1.6+) | See [documentation](https://docs.adventure.kyori.net/minimessage.html#the-components) and [live web editor](https://webui.adventure.kyori.net/)
close | - | Close the menu | `close`
chatcomponent | Message name in `config/chatcomponents.yml` | Send advanced messages (removed in 2.1.9: use `advmessage`) | `chatcomponent:examplemessage`
consolecommand | Command without prefix. Use `{player}` for player name. | Execute a command from the console | `consolecommand:economy deposit {player} 100`
delay | Delay in ticks and action separated by `:` | Execute another action with a delay | `delay:30:message:This message is sent 1.5 seconds later`
message | Text (colors supported) | Send a chat message | `message:&4Hello`
firstavailableserver | Server names separated by `:` | Send a player to the first available server | `firstavailableserver:skyblock1:skyblock2:skyblock3`
openmenu | Menu name (file name without extension) | Open a menu | `openmenu:lobbies`
playercommand | Command without slash prefix | Execute a command as the player | `playercommand:home`
randomserver | Server names separated by `:` | Send a player to a random server | `randomserver:skyblock1:skyblock2:skyblock3`
roundrobinserver | Server names separated by `:` | Send a player to a server in round robin mode | `roundrobinserver:skyblock1:skyblock2:skyblock3`
server | Server name from BungeeCord config | Teleport a player to a server | `server:skywars1`
sound | [Sound name](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Sounds) | Play sound | `sound:ENTITY_PLAYER_LEVELUP`
teleport | Location `worldname!x!y!z!yaw!pitch` | Teleport player to a location | `teleport:world!0.5!65!0.5!180!0`
toggleeffect | `name:amplifier[:duration]` | Toggle effect | `toggleeffect:SPEED:1` or `toggleeffect:JUMP:1:60`
togglehideothers | - | Toggle player hider | `togglehideothers`
url | URL | Send clickable message to open URL in browser | `url:https://example.com`

       