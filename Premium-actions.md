The action option specifies what the plugin should do when a player clicks an item. It consists of a prefix (e.g. srv), a colon (:) then text. 

## Examples
```yml
action: 'srv:prison'
action: 'msg:&aThis is a message'
action: 'consolecmd:say {player} clicked on an item'
```

## List of actions
| Shortcode        | Value                             | Description                                                                                                                                                                              |
|------------------|-----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| srv              | server name                       | Teleport a player to a server. The server name must match the server name in your BungeeCord config file exactly                                                                         |
| url              | url (with http(s)://              | Send the player a clickable message to open a URL                                                                                                                                        |
| world            | world name                        | Teleport the player to a world (to the spawn point)                                                                                                                                      |
| cmd              | command (without slash)           | Execute a command. The player will need permission for this command                                                                                                                      |
| consolecmd       | command (without slash)           | Execute a command from the console. You can use the {player} placeholder inside of the action                                                                                            |
| sel              | menu name (filename without .yml) | Open a different menu (submenu). When using this action, you can use the placeholder `{total}` in the item lore to display the total number of players on all servers inside the submenu |
| msg              | message                           | Send a message, color codes are supported                                                                                                                                                |
| toggleSpeed      | -                                 | Toggle speed effect                                                                                                                                                                      |
| toggleInvis      | -                                 | Toggle invisibility effect                                                                                                                                                               |
| toggleHideOthers | -                                 | Toggle visibility of other players, for the current player                                                                                                                               |
| close            | -                                 | Close the menu                                                                                                                                                                           |
| none             | -                                 | Do nothing (the menu will stay open)                                                                                                                                                     |
