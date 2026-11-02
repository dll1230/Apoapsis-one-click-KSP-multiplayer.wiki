# Hosting for friends

Run a server from your own PC while you play. It's free and takes about 5 minutes. The server is online only while your PC and Apoapsis are running; for an always-on world see **[[Hosting a Permanent Server]]**.

**You need:** the free **.NET 6 Runtime** from Microsoft. KSP isn't needed for the server itself.

## 1. Create the server
1. Open **Host a Server** and press **+**.
2. In **Configure**: give it a **name**, set a **password**, choose game mode, difficulty and time warp, and turn **Local only off**.
   - Leave **List publicly** off if it's just for friends.
3. Optional: pick mods in the **Mods** tab (see **[[Server Mods]]**).
4. Press **Install LMP server** (first time only), then **Start**.

## 2. Let your friends reach you (choose one)

**Easiest: a virtual LAN** (no router changes)
You and your friends all install the same one of **[Radmin VPN](https://www.radmin-vpn.com/)**, **[ZeroTier](https://www.zerotier.com/)** or **[Tailscale](https://tailscale.com/)** and join the same network. Use the IP it shows for you: Radmin starts with `26.`, Tailscale with `100.`.

👉 **Never used one? Follow the step-by-step [[Virtual LAN Guide]]** (setting up Radmin VPN, ZeroTier or Tailscale for you and your friends).

**Or: port forwarding**
On your router, forward **UDP 8800** and **TCP 8800** to your PC, then give friends your public IP (search "what is my IP").

**Either way, Windows Firewall must allow the ports.** Open **PowerShell as administrator** and run (change the numbers if your server uses different ports; the **Hosting Guide** tab shows your exact commands):

```powershell
New-NetFirewallRule -DisplayName "Apoapsis 8800 UDP" -Direction Inbound -Protocol UDP -LocalPort 8800 -Action Allow
New-NetFirewallRule -DisplayName "Apoapsis 8800 TCP" -Direction Inbound -Protocol TCP -LocalPort 8800,8900 -Action Allow
```

## 3. Send the invite
Press **Invite** at the top of the Host page, enter the IP from step 2, press **Copy code**, and send it to your friends. They paste it into **Servers → Direct connect**. The code includes your mod list, so Apoapsis installs the right mods for them.

You join your own server with the same invite, or with `127.0.0.1`.

## 4. Keep your world safe
- Use the **Saves** tab to back up the universe before big changes. You can restore a save while the server is stopped.
- **Duplicate** copies a server's settings and mods (and optionally its universe) to try something new without risking the original.
- You can run several servers, each with its own universe and mods. New servers get the next free ports automatically (8801/8901, …).
