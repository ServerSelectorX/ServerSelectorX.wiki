**If you didn't do much configuration it's recommended to delete everything and start over.** 

<br><br><br>Otherwise, follow the instructions below to manually update.

# Premium 2.0.0 or higher
Unfortunately there is no way to upgrade. Delete everything and start over.

# Premium 1.4.4
1. Stop the hub server
2. Remove ServerSelectorX free
3. Put ServerSelectorX premium in your plugins folder
4. Rename config.yml to config.yml.old
5. Edit all menu files. For every item **that is not a server** change
```
2:
  action: 'none'
  online:
      item: STONE
       [...]
```
to
```
2:
  action: 'none'
  item: STONE
  [...]
```
Again, not for items that are servers!

6. The dynamic motd feature has been replaced by a dynamic placeholder feature. Check [the default config](https://github.com/ServerSelectorX/ServerSelectorX/blob/master/src/xyz/derkades/serverselectorx/default-selector.yml) for an example.

7. Remove all server pinging related stuff from the config (ip, port, ping-server)
8. Start your server 