# Server mods

Apoapsis handles mods the way FiveM does: **the server decides which mods are used, and every player gets exactly those versions automatically** when they join.

## For players
- The **Join** window shows what the server needs (for example *"12 mods · 1.4 GB"*). Press **Download mods**, then **Launch & Join**.
- Every file is checked against its SHA-256 hash before it's installed.
- Mods that include **plugins** (code) need your approval before they're installed.
- Mods go into the **multiplayer copy only**, never into your normal game.
- Each server gets its own mod set. When you join a different server, Apoapsis swaps the mods; mods you've used before are kept and moved back in, so switching is quick.
- Downloads are kept in a shared **cache** (2 GB by default). You can change the cache folder or clear it in **Mod Manager**.

> **Joining by IP only?** Apoapsis can't see a server's mod list without an invite code, so it keeps your current mods and warns you. Ask the host for an invite code.

## For hosts
1. In **Host a Server**, open the **Mods** tab and pick mods from the **CKAN** catalogue. Dependencies are added and their versions pinned automatically.
2. Save, then start the server.
3. Share your **invite code**. It carries your exact mod list, so players get the same versions you chose.

**Tips**
- Keep packs small for public servers; every player has to download them.
- Changing mods? Stop the server, edit the Mods tab, start it again, and send players a **new** invite.
- **LMP part checks** (Configure tab) are off by default: Apoapsis already gives everyone the same mods. Turn them on only if you want LunaMultiplayer to refuse craft with parts outside its list.

## DLC
Mods can't install DLC. If the server or another player's craft uses **Making History** or **Breaking Ground** parts, every player needs that DLC. The Join window warns you when a server requires DLC you don't have.
