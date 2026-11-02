# Playing with friends using Radmin VPN, ZeroTier or Tailscale

A **virtual LAN** makes your PCs act as if they were on the same home network, even if your friends live far away. It's the easiest way to host for friends: **no router settings and no port forwarding**.

**How it works:** you and your friends install the same app and join the same private network. The app gives each PC a new IP address. Your friends connect to **your** address in that network.

**Which one?**
| App | Best for | Account needed | Your IP looks like |
|---|---|---|---|
| **Radmin VPN** ⭐ | Easiest for gaming groups | No | `26.x.x.x` |
| **ZeroTier** | Bigger or long-term groups | Host only | Usually `10.x.x.x` or `172.x.x.x` |
| **Tailscale** | Fast, reliable connections | Everyone | `100.x.x.x` |

Everyone must use the **same** app. If unsure, pick **Radmin VPN**.

---

## Radmin VPN (recommended)

### Host (you)
1. Download **Radmin VPN** from [radmin-vpn.com](https://www.radmin-vpn.com/) and install it.
2. Open it and click **Network → Create network**.
3. Enter a **network name** (for example `MyKSPServer`) and a **password**, then click **Create**.
4. Your **Radmin IP** is shown at the top of the window, next to your PC's name (it starts with `26.`). Right-click it to copy it.

### Friends
1. Install **Radmin VPN** from [radmin-vpn.com](https://www.radmin-vpn.com/).
2. Click **Network → Join network**, type the host's **network name and password**, and click **Join**.
3. The host's PC appears in the list with a **green** dot when it's connected.

---

## ZeroTier

### Host (you)
1. Make a free account at [my.zerotier.com](https://my.zerotier.com/) and click **Create A Network**.
2. Copy the **Network ID** (16 letters and numbers). Leave the network **Private**.
3. Install ZeroTier from [zerotier.com/download](https://www.zerotier.com/download/). Click the ZeroTier icon in the system tray → **Join New Network**, and paste the Network ID. If Windows asks whether your PC should be discoverable, click **Yes**.
4. Back on my.zerotier.com, open your network, scroll to **Members**, and tick **Auth** next to your PC (and next to each friend once they've joined).
5. Your IP is shown in the **Managed IPs** column next to your PC.

### Friends
1. Install ZeroTier from [zerotier.com/download](https://www.zerotier.com/download/) (no account needed).
2. Tray icon → **Join New Network** → paste the host's Network ID. Click **Yes** if Windows asks about being discoverable.
3. Tell the host you've joined, so they can tick **Auth** for you.

---

## Tailscale

### Host (you)
1. Install Tailscale from [tailscale.com/download](https://tailscale.com/download) and sign in (Google, Microsoft or GitHub account).
2. Your Tailscale IP (starts with `100.`) is in the Tailscale tray menu; click it to copy.
3. Share your PC with each friend: open the [admin console](https://login.tailscale.com/admin/machines), click **⋯** next to your PC → **Share…**, and send your friend the link.

### Friends
1. Install Tailscale and sign in with their own account.
2. Open the share link from the host and **accept** it. The host's PC now appears in their Tailscale menu.

---

## Then, in Apoapsis (all apps)

**Host**
1. Allow the game ports through Windows Firewall, once. Open **PowerShell as administrator** and run:
   ```powershell
   New-NetFirewallRule -DisplayName "Apoapsis 8800 UDP" -Direction Inbound -Protocol UDP -LocalPort 8800 -Action Allow
   New-NetFirewallRule -DisplayName "Apoapsis 8800 TCP" -Direction Inbound -Protocol TCP -LocalPort 8800,8900 -Action Allow
   ```
   (The **Hosting Guide** tab in Apoapsis shows these commands with your server's exact ports.)
2. In **Host a Server**, make sure **Local only** is **off**, then **Start** the server.
3. Press **Invite**, type your **virtual LAN IP** (the `26.`, `10.`/`172.` or `100.` address from above), press **Copy code**, and send the code to your friends.

**Friends**
1. Make sure the virtual LAN app is running and connected.
2. In Apoapsis, go to **Servers → Direct connect**, paste the invite code, and press **Join**. The right mods are installed automatically.

**You (the host)** join your own server with the same invite code, or with `127.0.0.1`.

---

## Problems?
- **Friends can't connect:** check that everyone is in the **same network** and connected (Radmin: green dot; ZeroTier: **Auth** ticked; Tailscale: share accepted), that **Local only** is off, and that you ran the firewall commands on the host PC.
- **Laggy or high ping:** with Radmin, a connection marked **relay** goes through Radmin's servers and is slower. Tailscale usually gives the most direct connection.
- **Can connect, but can't see each other in game:** see [[Troubleshooting]] (time-warp subspaces).
- **The app must stay running** on every PC while you play. Close it and you drop out of the game.
- Still stuck? Ask on [Discord](https://discord.gg/yPf4jnb4yv).
