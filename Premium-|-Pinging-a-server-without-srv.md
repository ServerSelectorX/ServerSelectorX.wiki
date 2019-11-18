This wiki page only applies to versions 1.4.4 and 2.0.0-rc-*(-legacy). If you are using v2.0.0+, there is no need for this workaround, [advanced items](https://github.com/ServerSelectorX/ServerSelectorX/wiki/Menu-items-v2#advanced) can have any action(s).

You may wish to use a command to send a player to a server, for example if you have a queuing system. You of course still want ServerSelectorX to display server information (status, placeholders, etc.). That won't work if you use `action: 'cmd:something'`.

From version 1.4.4, you can use multiple actions. For ServerSelectorX to display server information, you have to put `srv:yourserver` as your first action.

```
action:
 - 'srv:yourserver'
 - 'cmd:queue yourserver'
```
There's a problem here though: this will send the player to `yourserver` before even running the command. There's a hidden feature to prevent this, add __ to the start of your server name. When you open the server selector, ServerSelectorX will detect that the server name starts with __ and remove it. It will display server information as if the server is called `yourserver`. But, when you click on the item, ServerSelectorX will see that the server name starts with __ and doesn't send the player to a server. You might want to add an action to close the menu too, and possibly a nice message if your queuing plugin doesn't have one.

End result:
```
action:
 - 'srv:__yourserver'
 - 'cmd:queue yourserver'
 - 'msg:&aEntered queue to join yourserver!'
 - 'close'
```