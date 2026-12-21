# 🌌 Nebula Client

*The one file you need to play on Nebula SMP*

Hi, and welcome! 👋

> 🚀 **The server is open!** It opened on Saturday, December 19. Install the client and jump in.

**Nebula SMP** is a small, community modded Minecraft SMP. You start in a limited Overworld, then travel out to 12 custom-generated planets, each with its own unique biomes, mobs, ores, weather and music. The **Nebula Client** is how you get there. It's a normal Fabric mod (a single `.jar` file) that sets up everything the server needs, so you don't have to hunt down 70 mods by hand.

We know a lone `.jar` from a GitHub page can look a bit suspicious, and being careful is a good habit! So this page explains exactly what the client is, what it downloads, and where it gets it from. If something here doesn't make sense, ask us on Discord, we're happy to help.

📖 **Player wiki (full install guide with pictures of every step):** https://nebula-client-smp.github.io/wiki

---

## ⬇️ Which file do I download?

Open the [**Releases**](https://github.com/Nebula-Client-SMP/nebula-client/releases) page. The newest release is at the top. Open its **Assets** list and pick:

| File | What it's for |
|---|---|
| ✅ **`Nebula-Client-26.3.jar`** | **This is the one for Nebula SMP** (Minecraft Java 26.3). Also works in singleplayer. |
| `Nebula-Client-Lite-26.3.jar` | Lite: the client features only, for playing on **other** servers. Can't join Nebula SMP. |
| `Nebula-Client.jar` / `Nebula-Client-Lite-26.2.jar` | The same for Minecraft 26.2 (client features only, can't join Nebula SMP). |
| `deeperdarker-nebula-source.zip` | Source code for the part of the client that's based on Deeper and Darker (its license asks us to share it). You don't need this to play. |
| `sophisticatedbackpacks-nebula-source.zip` | Source code for our version of Sophisticated Backpacks (its license asks us to share it too). You don't need this to play. |
| `update.txt` | Used by the client's auto-updater. You don't need this. |

Every build gets its own number, so there are lots of releases.

## 🛠️ Installing (short version)

1. Make a **Fabric** profile for **Minecraft 26.3** (the free [Modrinth App](https://modrinth.com/app) is the easiest way) and give it **6 to 8 GB** of memory.
2. Put **`Nebula-Client-26.3.jar`** in that profile's `mods` folder. That's the only file you add. Fabric API is already inside it.
3. Start the game. A small **"Getting Nebula Ready"** window downloads the mods the server uses (from Modrinth, see below), then restarts the game by itself.
4. On the title screen, click **Join Nebula SMP**. The first time, the server gives you a short code to link your Discord account (you need to be in the Nebula SMP Discord). 🎉

💾 **Disk space:** about **2.5 GB** to start (Minecraft itself, the mods and the resource packs). Your maps, screenshots and worlds add more as you play, so leave a few GB free.

The [wiki's install guide](https://nebula-client-smp.github.io/wiki) walks through every step for Windows, Mac and Linux.

---

## 📦 What's inside the jar

- **Nebula SMP's own content:** the server's custom blocks, items, mobs and creative tabs, so they show up properly in your game.
- **Client features:** a movable HUD (FPS, coordinates, CPS and more), zoom, performance presets, a galaxy look for menus, the Nebula title screen, and a settings menu on **Right Shift**.
- **Quality of life:** auto updates, auto rejoin after a server restart, Discord status, and memory warnings.
- **Deeper and Darker:** our 26.3 port of the Deeper and Darker mod (we call it Nebula Deep). It's kept as its own open-source mod inside the jar, and its source code is attached to every release.
- **Sophisticated Backpacks:** our 26.3 port of Sophisticated Backpacks and Sophisticated Core (full client only). It's also kept as its own open-source mod inside the jar, with its source code attached to every release.
- **Fabric API**, so you don't need to download it separately.

## 🌐 What it downloads, and from where

The client **downloads its mods from [Modrinth](https://modrinth.com)**, the same mod site the Modrinth App and most launchers use. The only exceptions are a few Create add-ons, which come from GitHub (see **Create and machines** below). The client never runs installers or `.exe` files.

- It asks for an **exact version** of each mod on the list below, never "whatever is newest".
- Every file is checked against its **SHA-512 fingerprint** before it's used. If a download doesn't match, it's thrown away.
- **Your own mods are safe.** If you already have one of these mods, the client checks your copy on Modrinth: the same version is just used, an older one is swapped for the right one, and a file Modrinth doesn't recognize is switched off (renamed to `.disabled`), never deleted.
- Everything it installs is listed in **Mod Menu** in game, so you can always see what you have.

The only websites the client talks to are:

| Website | Why |
|---|---|
| **GitHub** | Checking for and downloading Nebula Client updates (this page), and a few Create add-ons |
| **Modrinth** | The mods and resource packs listed below |
| **Vanilla Tweaks** (vanillatweaks.net) | A few Vanilla Tweaks data packs, for singleplayer worlds only |
| **Mojang** (resources.download.minecraft.net) | Vanilla Minecraft's own sound and asset files, the same place your launcher gets them |

Some of the downloaded mods have online features of their own (for example **Essential**'s friends list and **Simple Voice Chat**). Those work the same way they would if you installed the mods yourself.

### Mods the server needs (Full client)

These match what's on the server, so you can see its blocks, mobs and items. Click any name to see it on Modrinth.

**Mobs and creatures**
[Alex's Mobs Continued](https://modrinth.com/project/kYIaHHfw) · [Friends&Foes](https://modrinth.com/project/POQ2i9zu) · [Variants&Ventures](https://modrinth.com/project/lNDRiXkY) · [Naturalist](https://modrinth.com/project/F8BQNPWX)

**Worlds, biomes and weather**
[Biomes O' Plenty](https://modrinth.com/project/HXF82T3G) · [Wilder Wild](https://modrinth.com/project/AtHRJSUW) · [BetterNether](https://modrinth.com/project/MpzVLzy5) · [BetterEnd](https://modrinth.com/project/gc8OEnCC) · [Snow](https://modrinth.com/project/XVnUIUAQ)

**Food and cooking**
[Farmer's Delight Refabricated](https://modrinth.com/project/7vxePowz) · [Chef's Delight](https://modrinth.com/project/pvcsfne4) · [My Nether's Delight Refabricated](https://modrinth.com/project/uIOfYdnw) · [Cooking for Blockheads](https://modrinth.com/project/vJnhuDde)

**Building and decoration**
[Macaw's Furniture](https://modrinth.com/project/dtWC90iB) · [Macaw's Trapdoors](https://modrinth.com/project/n2fvCDlM) · [Macaw's Roofs](https://modrinth.com/project/B8jaH3P1) · [Macaw's Paths and Pavings](https://modrinth.com/project/VRLhWB91) · [Macaw's Paintings](https://modrinth.com/project/okE6QVAY) · [Macaw's Stairs and Balconies](https://modrinth.com/project/iP3wH1ha) · [Macaw's Windows](https://modrinth.com/project/C7I0BCni) · [Macaw's Doors](https://modrinth.com/project/kNxa8z3e) · [Macaw's Fences and Walls](https://modrinth.com/project/GmwLse2I) · [Macaw's Bridges](https://modrinth.com/project/GURcjz8O) · [Macaw's Holidays](https://modrinth.com/project/rH20L2Lp) · [Macaw's Lights and Lamps](https://modrinth.com/project/w4an97C2) · [Rechiseled](https://modrinth.com/project/B0g2vT6l) · [Copper Rails](https://modrinth.com/project/vdIUVEqI) · [Nekoma's Fixed](https://modrinth.com/project/M5tLRhSi)

**Gameplay**
[Lootr](https://modrinth.com/project/EltpO5cN) (everyone gets their own loot from chests) · [Waystones](https://modrinth.com/project/LOpKHB2A) · [Simple Voice Chat](https://modrinth.com/project/9eGKb6K1) · [Shogi](https://modrinth.com/project/bi4iCmsw) · [The Immersive Music Mod](https://modrinth.com/project/EgBj3Bnf)

**Create and machines**
[Create Fly](https://modrinth.com/project/dKvj0eNn) (the Fabric version of Create) · [Create: Steam 'n' Rails](https://modrinth.com/project/create-fly-steam-n-rails-unofficial-port) · [Create Aeronautics](https://github.com/RhysSullivan/aeronautics-fabric-26.3), with Create: Simulated, Create: Offroad and the Sable physics engine

Create Aeronautics isn't on Modrinth for 26.3 yet, so it comes from an unofficial Minecraft 26.3 port on GitHub. Create: Simulated and Steam 'n' Rails each need one small fix from us so they start alongside our other mods, so the client downloads our fixed copies from this page's [releases](https://github.com/Nebula-Client-SMP/nebula-client/releases). Each fix is explained there, and nothing else in those files is changed. Create Aeronautics' art isn't in any of these files: the mod downloads it from its official Modrinth page the first time it starts.

**Recipes and visuals**
[JEI](https://modrinth.com/project/u6dRKJwZ) (recipe lookup) · [Just Enough Resources](https://modrinth.com/project/uEfK2CXF) · [Entity Texture Features](https://modrinth.com/project/BVzZfTc1) · [ColorLight](https://modrinth.com/project/DbLWxVRd)

**Resource packs**
[Modded Omelet](https://modrinth.com/project/modded-omelet) (nicer spawn eggs) · [Extra Villagers](https://modrinth.com/project/f9InwpYv) (villagers dressed for their planet) · [Soft Weather](https://modrinth.com/project/soft-weather) · [Dungeons and Taverns](https://modrinth.com/project/dungeons-and-taverns) (textures)

One more content mod from Modrinth isn't named here, because it's a surprise you're meant to find in game. It's downloaded and checked exactly like the others.

**Libraries** (helper mods the others need to run)
[CodxLib](https://modrinth.com/project/6oyMM4yX) · [Resourceful Lib](https://modrinth.com/project/G1hIVOrD) · [FrozenLib](https://modrinth.com/project/9KawNmQc) · [Balm](https://modrinth.com/project/MBAkmtvl) · [MezzConfig](https://modrinth.com/project/7tEfOcA7) · [YetAnotherConfigLib](https://modrinth.com/project/1eAoo2KR) · [SuperMartijn642's Core Lib](https://modrinth.com/project/rOUBggPv) · [SuperMartijn642's Config Lib](https://modrinth.com/project/LN9BxssP) · [Fusion](https://modrinth.com/project/p19vrgc2) · [GlitchCore](https://modrinth.com/project/s3dmwKy5) · [BCLib](https://modrinth.com/project/BgNRHReB) · [World Weaver](https://modrinth.com/project/RiN8rDVs) · [Cloth Config API](https://modrinth.com/project/9s6osm5g) · [TerraBlender](https://modrinth.com/project/kkmrDlKT) · [MRU](https://modrinth.com/project/SNVQ2c0g)

### Everyday client mods (Full and Lite)

Handy mods everyone gets. If you already have a newer copy of one of these, yours is kept. Each one can be hidden in the client's settings.

[AppleSkin](https://modrinth.com/project/EsAfCjCV) · [Chat Heads](https://modrinth.com/project/Wb5oqrBJ) · [Essential](https://modrinth.com/project/k2ZPuTBm) · [Jade](https://modrinth.com/project/nvQzSEkH) · [Mod Menu](https://modrinth.com/project/mOgUt4GM) · [Mouse Tweaks](https://modrinth.com/project/aC3cM3Vq) · [FerriteCore](https://modrinth.com/project/uXXizFIs) (uses less memory) · [Recipe Book Plus](https://modrinth.com/project/lzpmu9zY) · [Shulker Box Tooltip](https://modrinth.com/project/2M01OLQq) · [Xaero's Minimap](https://modrinth.com/project/1bokaNcj) · [Xaero's World Map](https://modrinth.com/project/NcUtCpym)

Plus [**Reimagined Intro**](https://modrinth.com/mod/reimagined-intro) and the libraries it needs, for the animated title screen. You can turn this download off with "Startup animation" in the Nebula settings.

### Optional mods (off until you turn them on)

Nothing here is installed unless you switch it on yourself in the client's settings (Right Shift, Nebula tab).

[Controlify](https://modrinth.com/project/DOUdJVEm) (controller support) · [Searchables](https://modrinth.com/project/fuuu3xnx) · [Better Advancements](https://modrinth.com/project/Q2OqKxDG) · [Crash Assistant](https://modrinth.com/project/ix1qq8Ux) · [Distant Horizons](https://modrinth.com/project/uCdwusMi) (see much farther; needs more memory) · [Item Highlighter](https://modrinth.com/project/cVNW5lr6) · [Iceberg](https://modrinth.com/project/5faXoLqX) · [Bridging Mod](https://modrinth.com/project/lO3s8hjs) · [YDM's Weapon Master](https://modrinth.com/project/qi1sj2da) · [Ping Wheel](https://modrinth.com/project/QQXAdCzh)

**The Lite client** only installs the everyday client mods, Reimagined Intro and any optional mods you turn on. It doesn't download the server's content mods.

---

## 🔄 Updates

When a new version is out, you'll see an **Update Now** window before the game loads. The client downloads the new jar from this page's Releases, swaps the file and starts again. While you play, it can also download updates in the background so they're ready next time you launch.

## 💜 Credits

- **[Vanilla Tweaks](https://vanillatweaks.net/)** for the packs used in singleplayer.
- **Deeper and Darker** by Kyanite Mods, which Nebula Deep is ported from (AGPL-3.0). The source for our version is attached to every release.
- **Sophisticated Backpacks** and **Sophisticated Core** by P3pp3rF1y (art by Ridanisaurus), from Salandora's Fabric port (GPL-3.0). Our version is unofficial, so please don't report its problems to them.
- **Create** by the Creators of Create, and **Create Fly**, its Fabric version, by ZurrTum.
- **Create Aeronautics**, **Create: Simulated** and **Create: Offroad** by the Simulated Team, and the **Sable** physics engine by RyanHCode. Thanks to RhysSullivan for the unofficial Minecraft 26.3 port we use.
- **Create: Steam 'n' Rails** by the Railways Team, and chaevsfe for the Create Fly 26.3 port (LGPL-3.0).
- Every mod author listed above. Their mods are downloaded straight from their own Modrinth or GitHub pages. The only files we host are the two Create add-ons with our small fix, as their licenses allow. Please go give them all some love! ⭐

See you in the stars! ✨

---

#### 📝 Fine print

**A note on AI.** In the spirit of being open with you: Nebula SMP's code was written with the help of Claude, an AI coding assistant. Every change was checked, tested and approved by a person on our team before it reached the server.

We do not support the use of generative AI for art. The server's textures and models come from human artists: the original Minecraft, mod and resource pack creators, and our own team. When we adapt existing art (for example, recoloring a texture for a new type of wood), we do it by editing the original pixels, never with an image generator.

**Artists wanted.** If you're an artist and would like to create original art for Nebula SMP, we'd love to hear from you. This is paid work, with the scope, rate and usage terms agreed with you up front. Reach out to us on the Nebula SMP Discord.
