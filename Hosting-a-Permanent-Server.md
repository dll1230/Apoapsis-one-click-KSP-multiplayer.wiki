# Hosting a 24/7 server (VPS)

Rent a small cloud server (a **VPS**) so your universe stays online even when your PC is off.

## 1. Rent a Windows VPS
Any provider works, for example **Hetzner, OVH, Contabo, Vultr** or **AWS Lightsail**.
- **Windows Server 2019 or newer**
- **2 vCPU, 4 GB RAM, 40 GB disk**
- A region near your players

This usually costs about **£5–15 a month**; Windows images cost a little more than Linux. Connect with **Remote Desktop** using the IP and password the provider gives you. KSP isn't needed on the server.

## 2. Install .NET and Apoapsis on the VPS
1. Install the **.NET 6 Runtime** from Microsoft.
2. Install Apoapsis (see **[[Installing]]**) and open **Host a Server**. It sets up the LunaMultiplayer server just like at home.

**Moving an existing world?** On your PC, save it in the **Saves** tab, copy the zip to the VPS (Remote Desktop file copy), and restore it there.

## 3. Open the ports
1. In the **provider's control panel**, allow inbound **UDP 8800** and **TCP 8800, 8900** in the firewall / security group.
2. On the VPS, open **PowerShell as administrator** and run:

```powershell
New-NetFirewallRule -DisplayName "Apoapsis 8800 UDP" -Direction Inbound -Protocol UDP -LocalPort 8800 -Action Allow
New-NetFirewallRule -DisplayName "Apoapsis 8800 TCP" -Direction Inbound -Protocol TCP -LocalPort 8800,8900 -Action Allow
```

## 4. Start it and share it
1. Set a name, a password (or none for a public server), game settings and mods. Turn **Local only off**.
2. Turn on **List publicly** if you want everyone to see it in the server browser.
3. Press **Start**.
4. Press **Invite**, enter the VPS's public IP (or a domain pointing at it), and share the code. Players who join with the invite get your mods automatically.

## 5. Keep it running
- When you leave Remote Desktop, **close the window (disconnect); don't sign out**. Signing out closes Apoapsis and stops the server.
- Back up regularly in the **Saves** tab.
- **Updating mods:** stop the server, change the **Mods** tab, start it again, and send players the new invite code.
