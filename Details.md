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

# PlaceholderAPI
LobbyGames supports PlaceholderAPI! No command is necessary to install the placeholders.
```
%lobbygames_game%
%lobbygames_score%
%lobbygames_time_played%
%lobbygames_opponent_name%
%lobbygames_arena_id%
%lobbygames_<game>_highscore%
%lobbygames_<game>_play_time%
%lobbygames_<game>_games_played%
%lobbygames_<game>_games_won%
%lobbygames_<game>_playercount%
%lobbygames_<game>_<arenaId>_score%
%lobbygames_<game>_<arenaId>_status%
%lobbygames_<game>_<arenaId>_playercount%
%lobbygames_<game>_leaderboard%
%lobbygames_<game>_leaderboard_line<number>%
%lobbygames_<game>_leaderboard_line<number>_player%
%lobbygames_<game>_leaderboard_line<number>_score%
%lobbygames_<game>_leaderboard_line<number>_rawscore%
```
For leaderboard placeholders, at least 1 global leaderboard must be set up.

## System Variables

Instead of putting MySQL credentials in config.yml, a more secure alternative is to have them as environment variables. Any environment variables will override the values in the config and the plugin will log which one's it found on server boot:

- `LOBBYGAMES_MYSQL_HOST`
- `LOBBYGAMES_MYSQL_USERNAME`
- `LOBBYGAMES_MYSQL_PASSWORD`
- `LOBBYGAMES_MYSQL_NAME`