# Settings
The options are explained in this section. Some options are marked as “Premium” and are only included in the Premium plugin.

## Debug
This function is used to display further messages in the console. This is required in certain support cases. There is corresponding information from Support to activate this. Activation without a reason only leads to further messages in the console or the log, so that the functions continue to be executed and no special functions are activated as a result (only information messages for support).
  
## SendStreamerListOnJoin
If this option is active, a message is sent to the player after joining the server to show which streamers are currently live.
If no streamers are live, no message will be sent. The list can also be executed manually with the command “/online”.
  
## DropOptions
Options are set here specifically for the drops. The setting is made in the sub-options
  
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
  
## 