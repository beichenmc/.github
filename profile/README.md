<p align="center">
  <img src="logo.svg" width="80" height="80" alt="BeichenMC logo">
</p>

<h1 align="center">BeichenMC <span lang="zh-Hans">北辰</span></h1>

<p align="center">
  An MIT-licensed Minecraft: Java Edition 26.4 server engine, Java 1.20–26.4 + Bedrock edge proxy, and WebAssembly plugin host built from scratch in Rust — with native folder/<code>.zip</code> datapacks, 27 free WASM plugins, and an optional Paper <code>.jar</code> JVM bridge.
</p>

<p align="center">
  <a href="https://beichen.uhce.top/">Website</a> ·
  <a href="https://beichen.uhce.top/downloads">Downloads</a> ·
  <a href="https://beichen.uhce.top/docs">Docs</a> ·
  <a href="https://beichen.uhce.top/plugins">27 MIT Plugins</a> ·
  <a href="https://beichen.uhce.top/tech">Tech Report &amp; Xeon Benchmarks</a> ·
  <a href="https://beichen.uhce.top/calculator">Calculator</a> ·
  <a href="https://github.com/beichenmc/beichenmc/discussions">Discussions</a>
</p>

<p align="center">
  <a href="https://beichen.uhce.top/">
    <img src="world-preview.jpg" alt="Minecraft 26.4 running on BeichenMC" width="100%">
  </a>
</p>

## Core Repository

| Repository | What it does | License |
|---|---|---|
| [`beichenmc`](https://github.com/beichenmc/beichenmc) | Standalone **Minecraft: Java Edition 26.4 server** (`beichenmc`) with native folder/<code>.zip</code> datapacks and optional Paper `.jar` JVM bridge, companion **Java 1.20–26.4 + Bedrock edge proxy** (`beichenmc-proxy`), and offline `.wasm` → `.cwasm` plugin precompiler (`beichen-plugin-compile`). Zero JVM at runtime by default; zero Mojang assets bundled. | MIT |
## 27 Free WebAssembly Plugins

Every plugin below is an independent MIT Rust/WebAssembly (`.wasm`) plugin built for BeichenMC. Download a release, drop it in `plugins/`, and restart — or search them interactively at [beichen.uhce.top/plugins](https://beichen.uhce.top/plugins).

### Protection & World Building
| Plugin | Description |
|---|---|
| [`beichen-builder`](https://github.com/beichenmc/beichen-builder) | Paced world editing, selections, brushes, undo/redo, and schematics (`//wand`, `//set`, `//copy`, `//paste`) |
| [`beichen-blocklog`](https://github.com/beichenmc/beichen-blocklog) | Block, container, and entity rollback logging (`/co i`) with non-blocking SQLite/MySQL |
| [`beichen-regions`](https://github.com/beichenmc/beichen-regions) | Region flags and protection with piston, fluid, explosion, and fire border guards |
| [`beichen-claims`](https://github.com/beichenmc/beichen-claims) | Player land claiming with trust levels, borders, and grief protection |
| [`beichen-worlds`](https://github.com/beichenmc/beichen-worlds) | Multi-world management, world import/creation, and portal linking |

### Admin & Staff Tools
| Plugin | Description |
|---|---|
| [`beichen-perms`](https://github.com/beichenmc/beichen-perms) | Permissions, groups, tracks, and live snapshot sync |
| [`beichen-vanish`](https://github.com/beichenmc/beichen-vanish) | Per-viewer vanish, silent chest opens, and staff stealth protection |
| [`beichen-inventoryrollback`](https://github.com/beichenmc/beichen-inventoryrollback) | Automatic inventory snapshots on death, join, quit, and world change (`/ir`) |
| [`beichen-inventorywatch`](https://github.com/beichenmc/beichen-inventorywatch) | Live `/invsee` & `/endersee` inspection and offline playerdata editing |
| [`beichen-cmdhide`](https://github.com/beichenmc/beichen-cmdhide) | Group-based command tab-complete filtering and blocked commands |
| [`beichen-customcmd`](https://github.com/beichenmc/beichen-customcmd) | Custom command aliases, scripts, and menu triggers |
| [`beichen-startcommands`](https://github.com/beichenmc/beichen-startcommands) | Delayed startup and player-join command automation |

### Essentials & Gameplay
| Plugin | Description |
|---|---|
| [`beichen-basics`](https://github.com/beichenmc/beichen-basics) | Homes, warps, TPA, spawn, kits, moderation helpers, and optional economy |
| [`beichen-teams`](https://github.com/beichenmc/beichen-teams) | Player teams and clans with alliances, friendly-fire toggles, team chat, and leaderboards |
| [`beichen-combattag`](https://github.com/beichenmc/beichen-combattag) | PvP combat tagging with countdown HUD and anti-logout penalties |
| [`beichen-graves`](https://github.com/beichenmc/beichen-graves) | Timed death graves with safe placement, locks, and quick-loot recovery |
| [`beichen-sit`](https://github.com/beichenmc/beichen-sit) | Player poses (`/sit`, `/lay`, `/crawl`, `/bellyflop`) and click-sit on stairs/slabs |

### Chat, Menus & Visuals
| Plugin | Description |
|---|---|
| [`beichen-chat`](https://github.com/beichenmc/beichen-chat) | Chat formatting, group prefixes, team routing, and channel modes |
| [`beichen-chatcolor`](https://github.com/beichenmc/beichen-chatcolor) | Player chat colors (`/chatcolor` GUI, hex, gradients, and group defaults) |
| [`beichen-anvilcolors`](https://github.com/beichenmc/beichen-anvilcolors) | Color and hex formatting codes for anvil item renames |
| [`beichen-tab`](https://github.com/beichenmc/beichen-tab) | Tablist header/footer, nametags, sidebar scoreboards, and bossbars |
| [`beichen-menus`](https://github.com/beichenmc/beichen-menus) | YAML chest GUI menus with pagination, requirements, and click actions |
| [`beichen-holograms`](https://github.com/beichenmc/beichen-holograms) | Display-entity holograms with MiniMessage styling and placeholders |
| [`beichen-npcs`](https://github.com/beichenmc/beichen-npcs) | Lightweight clickable NPCs with text-display nameplates |

### Voice & Integrations
| Plugin | Description |
|---|---|
| [`beichen-voice`](https://github.com/beichenmc/beichen-voice) | Proximity voice audio bridge over host UDP with group routing |
| [`beichen-discordbridge`](https://github.com/beichenmc/beichen-discordbridge) | Two-way Minecraft-to-Discord chat relay and account linking |
| [`beichen-feather-bridge`](https://github.com/beichenmc/beichen-feather-bridge) | Feather client bridge for Discord Rich Presence, mod control, and world sync |

---

<sub>BeichenMC is an unofficial MIT-licensed project with zero Mojang assets distributed in any repository or binary. Not an official Minecraft product; not approved by or associated with Mojang or Microsoft.</sub>
