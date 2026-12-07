<p align="center">
  <a href="https://beichen.uhce.top">
    <img src="hero-banner.png" alt="BeichenMC (北辰) — Pure Rust Minecraft 26.3 Server Engine, Multi-Version Proxy & WebAssembly Plugin Runtime" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://beichen.uhce.top"><img src="https://img.shields.io/badge/Website-beichen.uhce.top-e11d3f?style=flat-square" alt="Website"></a>
  <a href="https://github.com/beichenmc/beichenmc/releases/latest"><img src="https://img.shields.io/github/v/release/beichenmc/beichenmc?style=flat-square&label=Latest%20Release&color=e11d3f" alt="Latest Release"></a>
  <a href="https://github.com/beichenmc/beichenmc/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-e11d3f?style=flat-square" alt="MIT License"></a>
  <a href="https://github.com/beichenmc/beichenmc"><img src="https://img.shields.io/badge/Rust-1.98%2B-dea584?style=flat-square&logo=rust&logoColor=white" alt="Rust 1.98+"></a>
  <a href="https://github.com/beichenmc?q=beichen-&type=all"><img src="https://img.shields.io/badge/WASM%20Plugins-27%20MIT%20Repos-654ff0?style=flat-square&logo=webassembly&logoColor=white" alt="27 MIT WASM Plugins"></a>
</p>

<p align="center">
  <a href="https://beichen.uhce.top"><strong>Website</strong></a> ·
  <a href="https://github.com/beichenmc/beichenmc"><strong>Core Monorepo</strong></a> ·
  <a href="https://github.com/beichenmc/beichenmc/releases/latest"><strong>Downloads</strong></a> ·
  <a href="https://github.com/beichenmc/beichenmc/blob/main/docs/perf/v0.2.0-benchmarks.md"><strong>Benchmarks</strong></a> ·
  <a href="https://github.com/beichenmc/beichenmc/blob/main/docs/plugin-api.md"><strong>Plugin SDK</strong></a> ·
  <a href="https://github.com/beichenmc/beichenmc/blob/main/SECURITY.md"><strong>Security</strong></a>
</p>

---

High-performance, MIT-licensed **Minecraft: Java Edition 26.3 (protocol 777)** server engine (standalone `online-mode=true` or proxy-fronted) and **Java 1.20–26.3 / Bedrock Edition** edge proxy written in Rust, with a sandboxed **WebAssembly (`wasm32-wasip2`)** plugin ecosystem.

> [!IMPORTANT]
> **Disclaimer & Minecraft EULA:** BeichenMC is an unofficial open-source server and proxy implementation written in Rust with zero Mojang assets distributed in any repository or release binary. **NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.** Required runtime game data tables are extracted locally by the server operator from Mojang's official server JAR after accepting the [Minecraft EULA](https://aka.ms/MinecraftEULA) via `beichenmc --extract --accept-eula`.

---

## Core Stack

| Repository | Description | License |
|---|---|---|
| [`beichenmc`](https://github.com/beichenmc/beichenmc) | Unified Rust monorepo (**46 workspace crates**): **`beichenmc`** (MC 26.3 server with built-in Mojang `online-mode=true` auth & AES-128/CFB8 encryption, runtime data loader, SIMD worldgen, Stage 3 parallel tick, anticheat, profiler, WIT plugin runtime & MIT guest SDK), **`beichenmc-proxy`** (Java 1.20–26.3 `beichen-via`, native Bedrock/WebRTC `beichen-geyser`, Auth/Limbo, Moderation, Anti-Bot), and **`beichen-plugin-compile`** (offline `.wasm` → `.cwasm` AOT precompiler) | MIT |

---

## Official MIT WASM Plugins (27 Repositories)

Every plugin below is an independent Rust implementation targeting `wasm32-wasip2` against `beichenmc:plugin`, sandboxed inside Wasmtime, and licensed under MIT.

### World Editing, Regions & Protection
| Repository | Description |
|---|---|
| [`beichen-builder`](https://github.com/beichenmc/beichen-builder) | Paced world editing, selections, geometry brushes, and Sponge schematic support (`//wand`, `//pos1`, `//set`, `//copy`, `//paste`, `//undo`, `//schem`) |
| [`beichen-regions`](https://github.com/beichenmc/beichen-regions) | Region protection with WorldGuard-compatible commands, flags, spatial chunk indexing, inheritance, and block-physics border guards |
| [`beichen-claims`](https://github.com/beichenmc/beichen-claims) | Player land claiming with GriefPrevention-compatible commands, spatial chunk indexing, trust levels, flags, and border guards |
| [`beichen-worlds`](https://github.com/beichenmc/beichen-worlds) | Multi-world and portal management with Multiverse-compatible `/mv` and `/mvp` commands |
| [`beichen-blocklog`](https://github.com/beichenmc/beichen-blocklog) | Block, container, and chat audit logging & rollback (CoreProtect-compatible commands and columnar DEFLATE + Bloom storage) |

### Administration, Permissions & Moderation
| Repository | Description |
|---|---|
| [`beichen-perms`](https://github.com/beichenmc/beichen-perms) | Permissions, groups, tracks, and prefix/suffix resolver reading `luckperms_*` SQL schemas |
| [`beichen-vanish`](https://github.com/beichenmc/beichen-vanish) | Staff `/vanish` with per-viewer entity/tab hiding, silent container opens, and zero idle listener overhead |
| [`beichen-inventorywatch`](https://github.com/beichenmc/beichen-inventorywatch) | Live and offline inventory and enderchest inspection (`/invsee`, `/endersee`) |
| [`beichen-inventoryrollback`](https://github.com/beichenmc/beichen-inventoryrollback) | Automatic death/join/quit/world-change inventory snapshots and `/ir` restore GUI |
| [`beichen-cmdhide`](https://github.com/beichenmc/beichen-cmdhide) | Per-group Brigadier command tab-complete filtering and customizable plugin list reply |
| [`beichen-customcmd`](https://github.com/beichenmc/beichen-customcmd) | Custom command aliases, scripts, and chest-menu triggers |
| [`beichen-startcommands`](https://github.com/beichenmc/beichen-startcommands) | Delayed server startup and player-join console/player command automation |

### Essentials, Gameplay & Social
| Repository | Description |
|---|---|
| [`beichen-basics`](https://github.com/beichenmc/beichen-basics) | Modular server essentials (homes, warps, TPA, spawn, kits, moderation utilities, and optional economy) with EssentialsX-compatible commands |
| [`beichen-teams`](https://github.com/beichenmc/beichen-teams) | Player-managed teams and clans with roles, alliances, friendly-fire protection, team chat, and leaderboards |
| [`beichen-combattag`](https://github.com/beichenmc/beichen-combattag) | PvP combat tagger with diffed countdown HUD, command/border restrictions, and logout punishment |
| [`beichen-graves`](https://github.com/beichenmc/beichen-graves) | Timed death graves with safe placement, quick-loot/GUI recovery, locks, and zero idle overhead |
| [`beichen-sit`](https://github.com/beichenmc/beichen-sit) | Player sitting and poses (`/sit`, `/lay`, `/bellyflop`, `/crawl`, and click-sit on stairs/slabs/carpets) |

### Chat, Menus & Visuals
| Repository | Description |
|---|---|
| [`beichen-chat`](https://github.com/beichenmc/beichen-chat) | Chat formatting (LPC-compatible formats), unsigned delivery, `@` team routing, and `/chat` channel modes |
| [`beichen-chatcolor`](https://github.com/beichenmc/beichen-chatcolor) | Player chat color customization (`/chatcolor` GUI, hex, gradients, rainbow, and group defaults) |
| [`beichen-anvilcolors`](https://github.com/beichenmc/beichen-anvilcolors) | `&` and hex color/formatting codes for anvil item renames |
| [`beichen-tab`](https://github.com/beichenmc/beichen-tab) | Tablist header/footer, nametags, sidebar scoreboards, and bossbars with TAB-compatible configuration |
| [`beichen-menus`](https://github.com/beichenmc/beichen-menus) | YAML chest GUI menus with DeluxeMenus-compatible schemas, pagination, requirements, and click actions |
| [`beichen-holograms`](https://github.com/beichenmc/beichen-holograms) | Display-entity holograms with MiniMessage styling, dynamic placeholders, and multi-page support |
| [`beichen-npcs`](https://github.com/beichenmc/beichen-npcs) | Lightweight click-command NPCs with `text_display` nameplates and amortized look-at tracking |

### Voice & Client Bridges
| Repository | Description |
|---|---|
| [`beichen-voice`](https://github.com/beichenmc/beichen-voice) | Proximity voice protocol bridge (Simple Voice Chat 2.6.x-compatible AES-128-GCM wire protocol over `beichenmc:udp`) |
| [`beichen-discordbridge`](https://github.com/beichenmc/beichen-discordbridge) | Minecraft-to-Discord chat relay, webhook/bot polling, and account linking with DiscordSRV-compatible configuration |
| [`beichen-feather-bridge`](https://github.com/beichenmc/beichen-feather-bridge) | Feather Server API (protocol v6)-compatible Discord Rich Presence, mod control, and world sync bridge |

---

## Browse by GitHub Topic

Filter repositories in this organization by topic:
`beichenmc-core` · `beichenmc-plugin` · `world-tools` · `protection` · `moderation` · `admin` · `essentials` · `gameplay` · `chat` · `gui` · `voice` · `client-bridge` · `wasm32-wasip2` · `mc-26-3`
