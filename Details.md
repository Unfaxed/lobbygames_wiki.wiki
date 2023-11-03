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