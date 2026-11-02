# Server Settings Explained

What each option under **Host a Server → Configure** does.

## Basics
| Setting | What it means |
|---|---|
| **Name** | Shown in the server list and when players join |
| **Description / MOTD** | Short text in the list, and the message players see on joining |
| **Password** | Players need it to join. Leave empty for an open server |
| **Admin password** | Unlocks LMP's in-game admin tools. See [[Server Admin]] |
| **Max players** | How many can be on at once. 8 is comfortable for most home PCs |

## Gameplay
| Setting | What it means |
|---|---|
| **Game mode** | Sandbox (everything unlocked), Science (tech tree) or Career (tech tree + funds, contracts, reputation) |
| **Difficulty** | KSP's difficulty presets. Applies to the whole server |
| **Warp mode** | **Subspace**: everyone can time-warp on their own, and you "sync" to catch up with others. Best for most groups. **None**: nobody can warp. Good for tight co-op flights |
| **Cheats** | Allows KSP's cheat menu (infinite fuel etc.) for everyone |
| **Part checks** | LMP mod control. Leave **off** if you use Apoapsis server mods: the modpack decides what players have. Turn on only for a strict vanilla server |

## Network
| Setting | What it means |
|---|---|
| **Port** | The game port (default 8800). Players connect to `your-address:port` |
| **Web port** | LMP's small status page, used by launchers to show players and settings |
| **UPnP** | Asks your router to open the port automatically. Doesn't work on every router |
| **List publicly** | Puts your server in the public server list for everyone. Leave **off** for friends-only servers |
| **Public host** | The address players should use (a domain or IP). Empty uses your public IP |
| **Region / Tags / Rules / Website** | Extra info shown in the server list |

## Changing settings later
Stop the server, change things under Configure, then start it again. Your universe is kept. To try big changes safely, **Duplicate** the server first.

See also: [[Hosting for Friends]], [[Hosting a Permanent Server]].
