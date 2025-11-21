LobbyGames has API functionality. Most of the important functions are in the LobbyGames class (`me.c7dev.lobbygames.LobbyGames`). There are also custom events that can be used in the `me.c7dev.lobbygames.api.events` package.

**Note:** There are more complex public functions that offer slightly better performance because they assume certain prior conditions are met, have to do less lookups, etc. The functions below are the most basic ways to interact with the plugin, as these functions will perform all necessary checks and lookups. 

# Custom Events
The custom events are:
- `GameEndEvent`: Called when a game has disbanded.
- `GameWinEvent`: Called when a player wins a game.
- `PlayerJoinLobbyGameEvent`: Called when a player successfully runs /lg join.
- `PlayerQuitLobbyGameEvent`: Called any time a player leaves or gets kicked from a game. 
- `SpectatorJoinLobbyGameEvent`: Called when a spectator joins Soccer
- `SpectatorQuitLobbyGameEvent`: Called when a spectator leaves Soccer

Each event has the following functions:
- `getGameType()`
- `getPlayer()`: For singleplayer games
- `getPlayers()`: For multiplayer games
- `getTimePlayed()`: Seconds since the game started
- `getGame()`: Get game interface for more data (note that this game is now inactive).

In addition, GameWinEvent also has `getScore()`, the integer score from the game. In this case, `getPlayer()` returns the winner of the game.
For team games like soccer, a GameWinEvent will be called for all of the players in the winning team.

# LobbyGames class
Some useful functions in the `LobbyGames` class are:
- `joinPlayer(Player, GameType)`: Equivalent to the player using /lg join.
- `quitPlayer(UUID)`: Equivalent to the player using /lg quit.
- `getGame(UUID)`: Get the instance of a Player's game (described below).
- `getHighScore(UUID, GameType)`: Get the display score for the player for the game (Ex: "1:02" seconds in Minesweeper)
- `getHighScoreRaw(UUID, GameType)`: Get the integer value for the player's high score for the game.
- `getSecondsPlayed(UUID, GameType)`: Get the total duration the player has spent in the game type.
- `getTimesWon(UUID, GameType)`: Get the number of games the player has won in for the game type.
- `getArena(GameType, int id)`: Get an arena instance

Important: You will need an instance of the class to run these, which can be obtained with `LobbyGames.getInstance()`

# Game class
The backend uses the `Game` object to store data about the players, score, state, etc. of the game running in the arena. To get the Game a player is in, you can use `LobbyGames#getGame(Player)`. This will return null if the player is not in a game. Some useful functions in the `Game` interface are:
- `getGameType()`
- `getDuration()`: Number of seconds since the game started.
- `getPlayer1()`: For singleplayer games
- `getPlayers()`: For multiplayer games
- `getArena()`
- `isActive()`: If the game is currently running
- `wasActive()`: If the game is/was active in the present or past.

Each individual Game interface (`me.c7dev.lobbygames.games.Snake`, `.Soccer`, `.T048`, etc.) is an extension of the `Game` interface. Depending on the type of game, some common functions are:
- `getScore()` or `getScore(Player)`
- `win()`, `win(Player)`, or `die()`
- `reset()`: Brings the arena to its starting state. 

# Arena class
The `Arena` class is used to store all information about a defined arena, whether or not a game is currently running in it. 
- `getID()`: Return the arena ID
- `isHostingGame()`: If the arena is occupied
- `getHostingGame()`: Returns null if no game is running in the arena, otherwise returns the Game

# Example Code
A simple event that broadcasts a message and uses a formula to calculate a reward when a player gets a good score in Snake:
```
@EventHandler
public void onSnakeWin(GameWinEvent e) {
	if (e.getGameType() == GameType.SNAKE) {
		if (e.getScore() >= 100) {
			Bukkit.broadcastMessage(ChatColor.translateAlternateColorCodes('&', "&2&l" + e.getPlayer().getName() + " &a&lgot " + e.getScore() + " apples in Snake!"));
			vault.depositPlayer(e.getPlayer(), 100 + (e.getScore()/2.0));
		}
		else vault.depositPlayer(e.getPlayer(), 20);
	}
}
```