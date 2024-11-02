# Installation

1. [Download the plugin](https://www.spigotmc.org/resources/streamingmodule-free-spigot-bungeecord-support.119357/) and add it to the “/plugins/” folder ([or the Premium Version](https://www.spigotmc.org/resources/streamingmodule-premium.120029/))
2. [Downlaod SMLib](https://www.spigotmc.org/resources/smlib-used-for-streamingmodule.120579/) and add this to the "/plugins/" folder
3. > **Optional:** [Download PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) and add it to the “/plugins/” folder
4. Start the server. The plugin automatically generates a new folder with standard files in “/plugins/StreamingModule/”

# Setup
1. Use the command “/sm streamer add [twitch channel name]”
2. Go live on Twitch and join the Minecraft server
3. Execute the command “/twitch [your twitch name]”  
**ALL players (streamer AND viewers) must do this step once to connect to Twitch**
  
### Good to know
* If you change the interval, please use the command “**/sm reload force**” (with force) to change the background processes to the new values as well.
*  The streamer must be listed under "/online" to give drops. The live status will be updated **every 5 minutes** (fix value). Only in the **premium version**, you can use "/sm livecheck" to update the live status directly.
