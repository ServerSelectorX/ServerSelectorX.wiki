To create a new command, create a new file in the `command` directory. The filename should be the name of the command with the `.yml` extension, so `menu.yml` for `/menu`.

## Actions
A list of actions to perform when the command is executed. For example, to open a menu with the file `serverselector.yml`:
```yaml
actions:
  - 'openmenu:serverselector'### 
```
to send a message and send someone to a server:
```yaml
actions:
  - 'message:Teleporting you to the kitpvp server'
  - 'server:kitpvp'
```

## Permission
When set to true, a permission is required to run the command. If the player does not have the permission, the actions are not executed. The permission node is `ssx.command.<command>`. For example, if your command is `/menu` the permission would be `ssx.command.menu`

## Aliases
Aliases are alternate commands that perform the same action as the main command. For example, if you have a `/menu` command, you might also want to have the `/server` and `/servers` command that open the same menu. Add those commands to the list of aliases:
```yaml
aliases:
 - 'server'
 - 'servers'
```

## Description
Command description, displayed in the Bukkit /help command.

## Usage
Command usage, displayed in the Bukkit /help command. You can use placeholder `<command>` which is replaced with the name of the command.