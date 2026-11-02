# Privacy

Apoapsis has **no accounts, no telemetry and no analytics**.

## What it stores (on your PC only)
- Your settings, player name, favourite and recent servers
- Hosted servers, their universes and backups
- Downloaded mods (cached so you don't download them twice)
- Logs, for troubleshooting. Server and join passwords are never written to disk or logs.

Everything lives in `%AppData%\dev.apoapsis.launcher`. Uninstall and delete that folder to remove it all.

## What it connects to
- LunaMultiplayer's public server list, to show servers
- Game servers you choose to join, plus a ping to show latency
- Mod download hosts listed by CKAN, only when a server needs mods you don't have
- If you turn on **List publicly**, your server's name, address and settings go to the public server list

## Discord status
If the Discord app is running, Apoapsis tells it (locally, on your PC) what to show on your profile: "Playing Apoapsis" and the server you're on or hosting. Discord then shows that to your friends, like any game status. Turn it off in **Settings → Discord**.

## Bug reports
**Create bug report** makes a zip on your PC. Nothing is sent anywhere unless you post it yourself. Have a look inside first if you like: it's just logs and basic info (Apoapsis and KSP version).
