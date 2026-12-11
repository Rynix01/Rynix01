<p>
<a href="https://rynix.com.tr"><picture><source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/still-night.webp"><source media="(prefers-reduced-motion: reduce)" srcset="assets/still-day.webp"><source media="(prefers-color-scheme: dark)" srcset="assets/boom-night.webp"><img src="assets/boom-day.webp" width="846" alt="The name Rynix built from blocks on a floating island. A creeper drops in, blows it up, and then the whole thing rewinds."></picture></a>
</p>

Hi, I'm Murat, or Rynix online. I've been writing code since 2020. It was Discord bots back then, and now it's mostly things for Minecraft servers. I usually do the whole job myself, from the database to the box it runs on. Most of it goes out under [Nexuby](https://nexuby.net.tr).

## <img src="assets/brick.webp" width="36" height="36" align="top" alt=""> MCAPI.TR

A [server status API](https://mcapi.tr). Give it an address and you get players, version, MOTD, ping and icon back. It doesn't ask for an account or a key.

```console
$ curl https://mcapi.tr/api/v1/text/mc.hypixel.net/players
18350
```

It can draw, too. This is Hypixel right now:

[![Current status of mc.hypixel.net](https://mcapi.tr/api/v1/banner/mc.hypixel.net)](https://mcapi.tr/mc.hypixel.net)

- Java, old Java and Bedrock, including [NetherNet](https://mcapi.tr/bedrock-nethernet) servers that no longer answer a normal ping
- Up to 50 servers in one request
- Player history for the last 24 hours, 7 days or 30 days
- A [connection check](https://mcapi.tr/diagnostics) for when a server won't let you in
- Badges, widgets and a [banner editor](https://mcapi.tr/banner-editor)

| Use it from | How |
| --- | --- |
| [Node.js](https://github.com/Rynix01/mcapitr-minecraft-server-status-node) | `npm install mcapitr` |
| [Python](https://github.com/Rynix01/mcapitr-minecraft-server-status-python) | `pip install mcapitr` |
| Discord | [a bot you host yourself](https://github.com/Nexuby/minecraft-server-status-discord-bot) |
| Anything else | [API docs](https://mcapi.tr/api-docs) |

## <img src="assets/plank.webp" width="36" height="36" align="top" alt=""> Live Server Browser

A client mod that adds a server browser to Minecraft's multiplayer screen, using data from MCAPI.TR.

<p>
<img src="assets/mod-discover.webp" height="380" alt="The Discover tab, listing servers by player count">
<img src="assets/mod-compare.webp" height="380" alt="The Compare tab, with three servers on one 24-hour player chart">
</p>

You can look up any address, see how many players it had over the last month, put up to five servers on one chart, and join from there. If a connection fails, the disconnect screen gets a button that tells you which part broke.

Fabric, NeoForge and Forge, Minecraft 1.21.6 to 26.3. [Source](https://github.com/Nexuby/mcapitr-mod) and [downloads](https://github.com/Nexuby/mcapitr-mod/releases).

## <img src="assets/gold.webp" width="36" height="36" align="top" alt=""> NexAuctionHouse

An [auction house plugin](https://github.com/Rynix01/NexAuctionHouse) for Paper 1.21 and newer. Players can sell at a fixed price or take bids.

| Command | What it does |
| --- | --- |
| `/ah sell-all <price>` | list several items at once |
| `/ah bundle <price>` | sell a pile of items as one listing |
| `/ah history` | what you bought and sold |
| `/ah admin migrate <plugin>` | move over from AuctionHouse, CrazyAuctions, zAuctionHouse or AuctionMaster |

It works with seven economy plugins, and different listings can use different currencies. Last-second bids are covered by anti-snipe. If the server crashes while you're holding an item on the cursor, you get it back when you log in.

## <img src="assets/ore.webp" width="36" height="36" align="top" alt=""> More for servers

- **[NexDiscordLink](https://github.com/Nexuby/NexDiscordLink)** (Spigot, Paper 1.16.5+)<br>Links Minecraft accounts to Discord. Syncs roles, bans and nicknames, bridges chat, and adds 2FA with a QR code on an in-game map.
- **[NexHomes](https://www.spigotmc.org/resources/nexhomes-%E2%9C%A8-gui-hex-colors-icons-mysql-more.130365/)** (Spigot)<br>Homes with a GUI, icons and hex colors.
- **[NexMC](https://github.com/Rynix01/nexmc)** (Windows, macOS, Linux)<br>Desktop app for setting up and running a server. Installs Java for you and shows live CPU and RAM.
- **[MCTOOLS.TR](https://mctools.tr)** (Browser)<br>MOTD maker, color codes, startup flags, Spark reports, YAML and JSON checks.

## <img src="assets/tnt.webp" width="36" height="36" align="top" alt=""> Side projects

- [PluginLens](https://github.com/Rynix01/PluginLens) opens a plugin JAR in your browser and shows what the code touches: network, files, processes, reflection. The file is never uploaded.
- [Formixel](https://github.com/Rynix01/Formixel) turns a text description of a model into an editable Blockbench file. Still in progress.
- [OpenStoryTelling](https://github.com/Rynix01/OpenStoryTelling) makes short animated videos out of Turkish stories, with voices, music and subtitles.
- Some of the old Discord bots are still up: [earthquake info](https://github.com/Rynix01/deprem-bilgi-v14), [tickets](https://github.com/Rynix01/v14-ticket-tool-bot), [raid cleanup](https://github.com/Rynix01/discord-clear-raid-bot).

## What I work with

- **Languages:** TypeScript, JavaScript, Java, Python
- **Web:** Node.js, Fastify, Express, Next.js
- **Minecraft:** Paper, Velocity, Fabric, NeoForge, Forge
- **Data:** PostgreSQL, MySQL, MongoDB, Redis
- **Running it:** Linux, Docker, Cloudflare

## Find me

[rynix.com.tr](https://rynix.com.tr), [YouTube](https://youtube.com/@rynixdev), [Discord](https://discord.com/users/1028771305505423370)
