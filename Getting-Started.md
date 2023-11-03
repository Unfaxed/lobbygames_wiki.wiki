# **Welcome**
**Welcome to the LobbyGames wiki! You can download or update through the official [SpigotMC](https://www.spigotmc.org/resources/lobbygames.109780/) page.**
For commands, <> indicate a required parameter, and [] indicate an optional parameter.

# Installation
After downloading, put the jar file in your plugins folder and restart the server. It will work on the default config settings, but feel free to change these! To create your first arena, do /lg create <game>, then follow the instructions in chat to set the locations that the game needs.

# Discord Server
Whether you have installed the plugin or not, you are welcome to join our discord server to get your questions answered: [https://discord.gg/yx9hUByTzq](https://discord.gg/yx9hUByTzq). There are also **pre-built maps and translated config files** available upon verifying your purchase!

# Creating your first Arena
All Lobby Games happen inside an arena. You can create any number of arenas for as many games as you want. The arena is like the "screen" of the game -- you can build anything you want outside the arena (or use the pre-built maps), the plugin will only affect the blocks inside the arena. 

To create an arena, use the command `/lg create <game>`, then follow the instructions in chat to define the bottom-left, top-right, and spawnpoint of the arena. When you are done setting locations, you can use the command `/lg save` to create the arena! Players can join with `/lg join <game>`. 
If you want to set a leaderboard that is only for this arena, you can use `/lg set leaderboard` before you use /lg save. See the leaderboard section for more details. 

# Joining Games
Players can use the `/lg join <game> [arena id]` command to join a game. For singleplayer games, the plugin will not allow players to join an arena that is already occupied. If they try, they will be sent a configurable error message. For multiplayer games, if the game has not started, the player can join. If no arena id is specified in /lg join, the plugin will try to find an arena with waiting players. If there are none, it will go by ascending arena id. The /lg join command can be used through other plugins, such as GUI creators or NPCs. If the /lg join command does not work, the console can also use `/lgjoinplayer <player> <game> [arena id]`.

# Clickable Signs
LobbyGames also creates clickable signs that let players join a game. To create a basic clickable sign, write the following lines on any sign:
```

[JOIN]
<GameType>

```
When a player clicks, it is equivalent to them doing `/lg join <game>`. You can also add additional information, such as the specific arena ID. As an example,
```

[JOIN]
Tic Tac Toe:3

```
This sign will join the 3rd Tic Tac Toe arena.
You can also join the nearest arena relative to the player's location. This can be done by writing a "B" instead of the arena id. As an example,
```

[JOIN]
Pool:B

```
This sign will join the closest pool arena to the player. The game names and text for the [JOIN] line can be translated with the config file.

# Permissions
With default permissions, anyone can use the following:
```
/lg join <game> [arena id]
/snake, /soccer, /2048, etc.
/lg restart
/lg quit
```

With permission `lobbygames.command`:
```
/lg list [game]
/lg tp <game> <arena id>
```

With permission `lobbygames.kickplayer`:
```
/lg kick <player>
```

With permission `lobbygames.forcejoin`:
```
/lgjoinplayer <player> <game> [arena id]
```

With permission `lobbygames.admin`:
```/lg reload
/lg leaderboard <create|clear|delete> <game>
/lg create <game>
/lg delete <game> <arena id>
```

# Leaderboards
There are both global and local leaderboards. Global leaderboards are for all of the arenas for a particular game, local leaderboards are specific to that arena. 

To create a global leaderboard, use the command `/lg leaderboard create <game>`. This will place a new leaderboard where you are standing. You can also use `/lg leaderboard delete <game> [board id]` to remove the leaderboard. 

To create a local leaderboard specific to an arena, while creating the arena (/lg create), before you finalize with /lg save, use the command `/lg set leaderboard` to create the local leaderboard where you are standing. 

The leaderboard title, format, size, entry expiration time, and other properties can be configured.