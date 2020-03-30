# COMMANDS

## Base Commands

The base command for the game is `/hg`  
Here is a list of subcommands

### Join:
`/hg join <arena>`  
You can join an arena of your choosing  
**Permission**: `hg.command.join`  
**Default**: All players

### Leave:
`/hg leave`  
You can leave your current game arena  
**Permission**: `hg.command.leave`  
**Default**: All players

### Kit:
`/hg kit`  
You can choose your starter kit  
**Permission**: `hg.command.kit`  
**Default**: All players

### Spectate:
`/hg spectate <arena>`   
You can enter an arena and watch the other players without interrupting them.   
**Permission**: `hg.command.spectate`   
**Default**: All players if set to enable.

### List:
`/hg tp`  
Opens teleport menu while being in spectator mode.  
**Permission**: `hg.command.tp`  
**Default**: All players

### List:
`/hg list`  
List of all players in a game   
**Permission**: `hg.command.list`  
**Default**: All players

### ListGames:
`/hg listgames`  
List of all active games   
**Permission**: `hg.command.listgames`  
**Default**: All players
   
## Admin Commands

The base admin command for the game is `/hga`  
Here is a list of subcommands

### Stop:
`/hga forcestop <arena/all>`  
You can stop an active game or all active games  
**Permission**: `hg.stop`  
**Default**: OP

### Wand:
`/hga wand`  
Used to get the wand to create a new arena  
**Permission**: `hg.admin.command.wand`  
**Default**: OP

### Create:
`/hga create <arena> <min-players> <max-players> <time=seconds>`  
This command is used to create a new game arena  
**Permission**: `hg.admin.command.create`  
**Default**: OP

### Delete:
`/hga delete <arena>`  
This command is used to delete a game arena  
**Permission**: `hg.admin.command.delete`  
**Default**: OP

### TeleportWorld:
`/hga teleportworld <world_name>`  
This command is used to teleport to different world  
**Permission**: `hg.admin.command.teleportworld`  
**Default**: OP

### AddSpawn:
`/hga addspawn`  
Used right after creating a new arena, to add a new spawn point for players who enter the game.    
The minimum number of spawns must be greater than or equal to the max-players you entered in the create command  
**Permission**: `hg.admin.command.addspawn`  
**Default**: OP

### RandomChests:
`/hga randomchests <arena> <min-chests> <max-chests> <bonus-chest-chance>`   
Used to enable a random chest spawning to your arena. Plugin will choose random number of chests to create between min and max value. Bonus % chance to spawn barrel which will contain bonus items.
**Permission**: `hg.admin.command.randomchests`   
**Default**: OP 

### AddChest:
`/hga addchest`  
Used to add a new chest spawn point.
As spawn point it will take block you looking at while executing command.      
**Permission**: `hg.admin.command.addchest`  
**Default**: OP

### ConvertChests:
`/hga convertchests <arena-name>`  
Convert all chests in arena world to spawn points.
**Permission**: `hg.admin.command.convertchests`  
**Default**: OP


### ChestRefill:
`/hga chestrefill <arena> <time=seconds>`   
Used to add a chest refill time to your arena. The time will equal the remaining time left in your game (in increments of 30) that chests in your arena will refill. If you would like to cancel this, set time to 0.   
**Permission**: `hg.admin.command.chestrefill`   
**Default**: OP   

### ChestRefillNow:
`/hga chestrefillnow <arena>`   
Used to instantly refill chests.   
**Permission**: `hg.admin.command.chestrefillnow`   
**Default**: OP 

### SetSign:
`/hga setsign <arena>`  
After you have created your new arena, you will now want to create your sign for your game.    
Place sign on a wall horizontally. Whilst looking at the it, run this command.  
**Permission**: `hg.admin.command.setsign`  
**Default**: OP

### SetExit:
`/hga setexit`  
This will set the exit point for your arenas   
**Permission**: `hg.setexit`  
**Default**: OP

### ForceStart:
`/hga forcestart <arena>`  
This is used to force start a game, even if there's not enough players in the game  
**Permission**: `hg.admin.command.forcestart`  
**Default**: OP

### Toggle:
`/hga toggle <arena>`  
Toggles and arena to locked/unlocked   
**Permission**: `hg.admin.command.toggle`  
**Default**: OP

### Reload:
`/hga reload`  
Reloads the HungerGames configs  
**Permission**: `hg.admin.command.reload`  
**Default**: OP