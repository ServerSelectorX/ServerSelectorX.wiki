# Action
The `action` option specifies what the plugin should do when a player clicks an item. It consists of a prefix (e.g. `srv`), a colon (`:`) then text.

# List of actions

## Server
Teleport player to server. The server name must match the server name in your BungeeCord config exactly.

`action: 'srv:skywars'`

## URL
Send player a clickable message to open a URL. The clickable message can be changed by modifying `url-message` at the top of the config.

`action: 'url:https://example.com/'`

## World
Teleport player to world

`action: 'world:skyblock'`

## Command
Execute a command. The player will need permission for this command. No / before the command.

`action: 'cmd:gamemode 1'`

### Run command from console instead of from player
`action: 'consolecmd:gamemode 1 {player}'` (Premium version only)

## Open submenu
Open another selector (for submenus for example)

`action: 'sel:uhc-servers'`

If you set the ip to 'submenu' and ping-server to true, {online} and {max} will be the combined number of players of all servers in the submenu.`

## Send message
`action: 'msg:&1This &2is &3a &4message'`

## Close selector
`action: 'close'`

## Do nothing
Server selector stays open

`action: 'none'`