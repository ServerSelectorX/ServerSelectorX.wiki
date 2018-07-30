# Action
The `action` option specifies what the plugin should do when a player clicks an item. It consists of a prefix (e.g. `srv`), a colon (`:`) then text.
## Multiple actions (premium only, coming soon)
Make the option a list:
```
action:
 - 'sel:kitpvp'
 - 'msg:You opened the kitpvp menu'
```
Important: You cannot have more than one `sel` or `srv` action. In addition, `sel` and `srv` actions must be put as first in the list.
***

# List of actions

## Server
Teleport player to server. The server name must match the server name in your BungeeCord config exactly.

`action: 'srv:skywars'`

## URL
Send player a clickable message to open a URL.

`action: 'url:https://example.com/'`

## World
Teleport player to world

`action: 'world:skyblock'`

## Command
Execute a command. The player will need permission for this command. No / before the command.

`action: 'cmd:gamemode 1'`

### Run command from console instead of from player
`action: 'consolecmd:gamemode 1 {player}'` (Premium version only)

### BungeeCord commands (ServerSelectorX 3.2.4+)
For bungeecord commands, add a bungeecmd: prefix. This requires https://www.spigotmc.org/resources/commandsync.115/ to be installed. 

`action: 'bungeecmd:glist'`

## Open submenu
Open another selector (for submenus for example)

`action: 'sel:uhc-servers'`

Premium version: You can use the {total} placeholder in the lore to display the total amount of players in all servers in the submenu

Free version: If you set the ip to 'submenu' and ping-server to true, {online} and {max} will be the combined number of players of all servers in the submenu.`

## Send message
`action: 'msg:&1This &2is &3a &4message'`

## Toggle speed effect
`action: 'toggleSpeed'` (Premium version only)

## Toggle invisibility effect
`action: 'toggleInvis'` (Premium version only)

## Hide other players
`action: 'toggleHideOthers'` (Premium version only)

## Close selector
`action: 'close'`

## Do nothing
Server selector stays open

`action: 'none'`