# General
This page lists the permissions that can be used to optimize the usage of AdvancedLogger and use its different features.

***

## Permissions

### commands
* `Avl.commands.*` - allows the usage of all /avl commands
  * Not required when executing a command via console

Includes the following permissions _(can also be assigned solo)_:
  * `Avl.commands.cmdspy` - required for the cmdspy command
  * `Avl.commands.modlist` - required for the modlist command

### bypass
* `Avl.bypass.*` - gives the player all bypass permissions

Includes the following permissions _(can also be assigned solo)_:
* `Avl.bypass.chat` - bypass logging of the players chat activity
* `Avl.bypass.commands` - commands can't be executed on a player with this permission
  * e.g. the /avl modlist <playerName> command
* `Avl.bypass.account` - bypass logging of the players ip adress, username and used mods
* `Avl.bypass.join` - bypass logging of the join date and total join count for a player with this permission
* `Avl.bypass.quit` - bypass logging of the quit date and total quits count for a player with this permission
* `Avl.bypass.death` - bypass logging of the players death
  * If the player got killed by another player this permissions also blocks a increase in the kill count in the log for the other player
* `Avl.bypass.kill` - bypass logging of which player this player, with this permission, has killed