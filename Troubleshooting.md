# Troubleshooting

### "Windows protected your PC" when installing
The beta isn't code-signed yet. Click **More info → Run anyway**.

### KSP not found, "KSP invalid" or "Data folder not found"
Your KSP install is incomplete. In Steam, right-click **Kerbal Space Program → Properties → Installed Files → Verify integrity of game files**, then press **Detect** again in **Settings → KSP installation**.

### I can't see my friend in game
You're probably on different **subspaces** (different time-warp positions). Press **Sync** in the LunaMultiplayer status window. Craft parked within about 100 m of the launch pad can also be hidden by LMP's safety bubble.

### My friend's craft is invisible
It probably uses **DLC parts** (Breaking Ground or Making History) that you don't own. LunaMultiplayer can't load craft with parts you don't have.

### Friends can't connect to my server
- **Local only** must be **off** in Configure.
- Windows Firewall must allow the ports; see **[[Hosting for Friends]]**.
- With port forwarding: check that **UDP 8800** is forwarded to the right PC and that you gave friends your **public** IP.
- With Radmin/ZeroTier/Tailscale: everyone must be in the **same network**, and you must give them the IP that app shows.

### My hosted server doesn't appear in the server browser
Turn on **List publicly** in Host a Server → Configure (0.9.3 or newer), then restart the server. It can take a minute to show up. Friends can always join with an invite code.

### Wrong, missing or broken mods
**Mod Manager → Clear cache**, then join again. Make sure you joined with the host's **latest** invite code.

### KSP takes ages to load with a big modpack
The first load of a large pack can take several minutes while ModuleManager builds its cache; later loads are faster. Set **Texture quality = Half** in Game settings.

### "Join our Discord" or other links don't open
Update to **0.9.3 or newer**; earlier versions couldn't open links. The invite is https://discord.gg/yPf4jnb4yv.

### My Discord status doesn't show
- The **Discord desktop app** must be running (the browser version can't show game status).
- In Discord: **User Settings → Activity Privacy → Share your detected activities** must be on.
- In Apoapsis: **Settings → Discord → Show my activity on Discord** must be on (0.9.4 or newer).
- Start Discord before or after Apoapsis; it reconnects within about 20 seconds.

### Sending us a log
**Settings → Logging & diagnostics → Create bug report** (0.9.4 or newer) saves one zip with your logs and opens its folder. Attach it to your message on [Discord](https://discord.gg/yPf4jnb4yv) or in an [issue](https://github.com/dll1230/Apoapsis-one-click-KSP-multiplayer/issues/new/choose), and say what you were doing. Logs don't contain server passwords.

On older versions, use **Open folder** and attach the newest log.
