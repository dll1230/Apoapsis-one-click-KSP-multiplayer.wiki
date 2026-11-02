# Server Admin

How to run your server once it's up: console commands, the admin password and backups.

## The console
In **Host a Server**, open your server's **Console** tab and type in the box under the log. Commands start with `/`. Type `/help` to get the full list from the server itself.

| Command | What it does |
|---|---|
| `/help` | Lists every command |
| `/listclients` | Lists connected players |
| `/countclients` | Shows how many players are connected |
| `/say <message>` | Sends a message to everyone |
| `/kick <player> [reason]` | Kicks a player (they can rejoin) |
| `/ban <player> [reason]` | Bans a player. Bans are kept in `LMPPlayerBans.txt` in the server folder |
| `/dekessler` | Removes debris from the universe |
| `/nukeksc` | Removes **all** vessels at the KSC, runway and launchpad |
| `/clearvessels` | Removes **all** vessels that match what you specify. Use carefully |
| `/listlocks` | Shows who controls which vessel (useful when a craft gets "stuck") |
| `/vessel info <name or id>` | Shows details about a vessel |
| `/setfunds <value>` / `/setscience <value>` | Sets funds or science (Career/Science) |
| `/backup now` | Saves a backup straight away |
| `/connectionstats` | Shows network traffic |
| `/restartserver` | Restarts the server |
| `/changesettings <file> <setting> <value>` | Changes a setting while running. `<file>` is `settings`, `gameplaysettings` or `debugsettings` |

⚠️ `/nukeksc` and `/clearvessels` can't be undone. Take a backup first.

## Admin password
Set an **Admin password** under Configure. Players who know it can use LMP's in-game admin tools (kick, ban, clear debris) from inside KSP. Only give it to people you trust.

## Backups
- LMP saves the universe regularly on its own.
- Apoapsis can also zip the whole universe: **Host a Server → your server → Saves → Save universe now**. Give it a name like `before-mun-base`.
- **Restore** replaces the current universe with the backup. Stop the server first.
- **Duplicate** copies a server (optionally with its universe) so you can test changes on the copy.

## Players can't see their craft / desync
1. `/listlocks` to see if someone is holding a lock.
2. Ask everyone to go back to the Space Centre, then `/dekessler` if there's a lot of debris.
3. `/restartserver` as a last resort.

See also: [[Server Settings Explained]], [[Server Mods]], [[Troubleshooting]].
