## Debug
This function is used to display further messages in the console. This is required in certain support cases. There is corresponding information from Support to activate this. Activation without a reason only leads to further messages in the console or the log, so that the functions continue to be executed and no special functions are activated as a result (only information messages for support).
  
## SendStreamerListOnJoin
If this option is active, a message is sent to the player after joining the server to show which streamers are currently live.
If no streamers are live, no message will be sent. The list can also be executed manually with the command “/online”.
  
## DropOptions
### Interval
The Interval option is specified in minutes. StreamingModule checks every X minutes whether viewers are allowed to receive drops on Twitch. The timer is a global timer and runs in the background.
The command “/sm timer” can be used to check when the next drop will be issued.
  
### DropChance
The DropChance is specified as a percentage. This defines how many viewers should receive a reward per interval. The calculation is carried out as follows:
Current viewers of the streamer * DropChance. At least one viewer will always receive a reward. For the basic number of eligible viewers, all viewers are taken into account, regardless of whether they play Minecraft or not.
  
### RandomDrops
This specifies the number of commands to be executed per drop from the list of “Drops”. The number is per viewer. The exact commands are randomly generated per viewer.
  
### AllowMultiStreams
This option can be used to control whether viewers can be in several streams at the same time and thus increase the chance of a drop. If the value is set to “false”, the first streamer where the viewer was found is recognized. The viewer is then no longer authorized to receive a drop for the other streamers.
  
### DropsPerStreamer
This option can be used to control whether viewers can watch multiple streamers at the same time and therefore increase their chance of drops. If this option is set to “false”, viewers will only be considered for the drop selection for the first streamer for which they were recognized.
  
### DropsOnlyForOnlinePlayers
If this option is active, the viewer must be in the Twitch stream and logged in to the Minecraft server at the same time. If the viewer is not on the server and this option is active, they cannot receive any drops.
  
### DropsOnlyForFollower
If this option is active, the viewer must follow the streamer. If the viewer does not follow the streamer and this option is active, they cannot receive any drops.
  
## BlacklistWorlds
World names in which no drops are to be awarded to players can be entered here. If players are currently in this world when they receive a drop, the drop is saved offline and output if the player is in a permitted world for drops.
For example, drops can be deactivated in worlds with creative mode.
  
## Drops
All available drops can be defined as Minecraft commands here. Everything can be a drop for the viewers, as long as the command can be executed in the console.
When executed, the commands are executed as “Console” so that the player does not need authorization for the command.
Commands from external plugins can also be used.
Each line is a single drop. If more than one command is to be executed per drop, several commands can be written one after the other. The individual commands are separated by a pipe and executed by the plugin one after the other.  
[_For placeholders in the commands, take a look at the list of internal placeholders_](https://github.com/morelaid/StreamModule/wiki/Placeholders#internal-placeholders)
  
## SQLSettings
### Enable
If this option is active, a connection to the SQL database is established. The information that can be filled in below is used for this. If the option is set to “false”, a local database (SQLite) is created automatically. If you do not want to use a database, leave this option set to “false” and ignore the other options for the SQLSettings.
  
### Driver
A JDBC driver can be specified in this option. If you want to connect to something other than a MySQL database, the setting is possible here. In most cases, no change is necessary.
  
### Server
Enter the IP address of your SQL server here so that the plugin can connect to the server. Make sure that access to the database is allowed.
  
### Port
  
### Database
 
### User
  
### Password
  
## TwitchChatFormat
