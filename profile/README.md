<p align="center">
  <img src="logo.svg" width="80" height="80" alt="BeichenMC logo">
</p>

<h1 align="center">BeichenMC <span lang="zh-Hans">北辰</span></h1>

<p align="center">
  <strong>v1.0.0-alpha.1 — rewritten in Rust, now re-rewritten in <a href="https://github.com/anomalyco/blood">Blood</a> 0.0.23.</strong><br>
  An MIT-licensed Minecraft: Java Edition 26.4 server engine, Java 1.20–26.4.1 + native Bedrock 1.26.70 edge proxy, and native <code>.so</code> / <code>.xbmod</code> modding platform — with 27 built-in MIT plugins and an optional GPLv3 Paper JVM bridge.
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

## Core Repositories

| Repository | What it does | License |
|---|---|---|
| [`beichenmc`](https://github.com/beichenmc/beichenmc) | Standalone **Minecraft: Java Edition 26.4 server engine** in Pure [Blood `0.0.23`](https://github.com/anomalyco/blood) (pre-alpha compiler/runtime) — `78` workspace packages, `988/988` Blood tests, `42/42` unreduced Vanilla 26.4.1 differential oracles, full Vanilla 26.4.1 worldgen (`Overworld`, `Nether`, `End`) + flat, **27 built-in MIT capability-isolated (`caps: []`) hot-reloadable `.so` plugins**, Pure-Blood Native Modding SDK (`.xbmod`: custom items/blocks/entities/recipes, synced registries, SHA-1 merged server resource pack, `beichen:mod/*`), hardened plugin safety (`ABI_SCHEMA_HASH`, `sigsetjmp` 3-fault/60s quarantine, 8-rev auto-rollback ring, `SimHost`), zero-drop live hot restart, and unguarded trusted native bridge dispatch (`HotLoader.invoke_unguarded`). Zero JVM at runtime by default; zero Mojang assets bundled. *(Rust `v0.5.x` is archived on branch [`rust-v0.5`](https://github.com/beichenmc/beichenmc/tree/rust-v0.5), tag `v0.5.8-rust`.)* | MIT |
| [`beichenmc-proxy`](https://github.com/beichenmc/beichenmc-proxy) | Companion **Java 1.20–26.4.1 (`763–779`) + native Bedrock 1.26.70 (`2225`/`2259`) edge proxy** in Pure Blood `0.0.23` + minimal OpenSSL 3 C shim, with RakNet v11 + NetherNet WebRTC and Velocity v4 Modern Forwarding. | MIT |
| [`beichen-paper-bridge`](https://github.com/beichenmc/beichen-paper-bridge) | Optional headless **Paper / Spigot / Bukkit JVM bridge** (isolated repo; no Fabric, NeoForge, or Mixin): Pure Blood `0.0.23` (`--emit cdylib`) + JDK 25 `java.lang.classfile` agent (`35.1 KiB` vs `8.88 MiB` ByteBuddy, `259×` smaller, `0` ByteBuddy, `31` classes / `150` methods / `0 VerifyErrors`) + JDK 25 FFM hot-path transport (`3.3×–9.1×` faster than JNI: `getBlock` `4.12×`, `setBlock` `3.46×`, `sendPacket` `5.28×`/`8.39×` ring-64, `worldQuery` `9.10×`, `entityQuery` `4.13×`). Runs embedded HotSpot at full C2 JIT speed without `-Xint`, and skips mapping `libjvm.so` entirely when `paper-plugins/` is empty. | GPLv3 |
| [`beichenbiomes`](https://github.com/beichenmc/beichenbiomes) | Native 3D/2D Minecraft seed viewer and GPU seed finder. | MIT |

## Verified Benchmarks (`v1.0.0-alpha.1`)

Bare-metal **Xeon Platinum 8268 @ 2.90 GHz**, `4c` pinned (`taskset -c 0-3`), clients on `4-5`, Debian 13, 3-trial medians, full Vanilla `26.4.1` worldgen (`seed=424242`, `vd=6`).

- **Blood `v1.0.0-alpha.1`**: Blood `0.0.23` (`--release --opt 3 --lto full --pgo use=... --export-rt`, `x86-64-v3`)
- **Rust `v0.5.11`**: `x86_64-v4` AVX-512
- **Vanilla `26.4.1`**: Temurin JDK 25 (`-Xms2048M -Xmx2048M`)

| Metric | Blood `v1.0.0-alpha.1` | Rust `v0.5.11` (AVX-512) | Vanilla `26.4.1` |
|---|---|---|---|
| **Server binary** | **`25.56 MiB`** (`3.11×` smaller vs Rust) | `79.43 MiB` | `61.21 MiB` `.jar` |
| **Cold boot `4c` / Idle RSS** | `1,518 ms` / **`146.8 MiB`**<br>*(+38 `.so` plugins: `1,502 ms` / `153.2 MiB`, `+6.4 MiB`)* | **`1,116 ms`** / `168.8 MiB` | `13,034 ms` / `1,412.9 MiB` |
| **`mobs500`** *(500 zombies, 10s)* | **`5.94 ms`** mean / **`8.87 ms`** p99<br>**`4.53 ms`** RTT p99 / **`1.85 s`** CPU / **`164.2 MiB`** HWM<br>*(`1.62×` faster MSPT, `2.42×` less CPU, `2.16×` less RAM vs Rust)* | `9.60 ms` mean / `13.80 ms` p99<br>`10.36 ms` RTT p99 / `4.48 s` CPU / `355.0 MiB` HWM | `22.00 ms` mean / `54.40 ms` p99<br>`41.87 ms` RTT p99 / `23.10 s` CPU / `1,918.8 MiB` HWM |
| **`idle20`** *(20 players, `vd=6`)* | `10.90 ms` mean / `15.75 ms` p99<br>**`1.33 s`** CPU / **`370.3 MiB`** HWM<br>*(`10.1%` less CPU, `1.86×` less RAM vs Rust)* | **`8.40 ms`** mean / **`13.20 ms`** p99<br>`1.48 s` CPU / `687.0 MiB` HWM | `20.80 ms` mean / `47.70 ms` p99<br>`5.91 s` CPU / `2,548.1 MiB` HWM |
| **`stream20`** *(20 walking, strict 4s)* | **`1,411` unique chunks** (`0` dupes, `+15.8%` vs Rust, `2.80×` vs Vanilla)<br>**`393.2 MiB`** HWM (`1.82×` less vs Rust, `6.48×` less vs Vanilla)<br>`19.25` TPS / `46.10 ms` MSPT / `33.77 ms` RTT p99 | `1,218` unique chunks<br>`714.7 MiB` HWM<br>`19.98` TPS / **`22.60 ms`** MSPT / **`2.86 ms`** RTT p99 | `504` unique chunks<br>`2,546.8 MiB` HWM<br>`20.10` TPS / `26.20 ms` MSPT / `89.07 ms` RTT p99 |
| **Pregen** *(`seed=20260930`, `r=96`, `729` ch)* | `xb_pregen_pgo`: `1t` `63.2 ch/s` (`142.3 MiB`)<br>`4t` **`187.9 ch/s`** (`+15.1%`, **`153.4 MiB`**)<br>`6t` **`245.9 ch/s`** (`+23.8%`, **`153.8 MiB`**) | `beichen-pregen v0.4.18`: `1t` **`64.3 ch/s`** (`366.8 MiB`)<br>`4t` `163.3 ch/s` (`480.0 MiB`)<br>`6t` `198.6 ch/s` (`535.3 MiB`) | — |

Highlights vs Rust AVX-512 & Vanilla: **`mobs500`** `1.62×` faster MSPT (`3.70×` vs Vanilla), `12.5×` less CPU & `11.7×` less RAM than Vanilla; **`6t` pregen** `245.9 ch/s` (`+23.8%`); **`1.8×–3.5×` less RAM** than Rust across active workloads (`1.86×` `idle20`, `1.82×` `stream20`, `2.16×` `mobs500`, `3.1×–3.5×` `4t`/`6t` pregen).

## 27 MIT Plugins

In **`beichenmc` `v1.0.0-alpha.1`**, all 27 MIT plugins ship **natively as Pure-Blood `.so` plugins** (`caps: []`, hot-reloadable with `ABI_SCHEMA_HASH` checks, `sigsetjmp` 3-fault/60s quarantine, and 8-rev auto-rollback). The standalone repositories below remain available for **`rust-v0.5` WebAssembly (`.wasm`)** users — browse them interactively at [beichen.uhce.top/plugins](https://beichen.uhce.top/plugins).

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

<sub>BeichenMC is an unofficial MIT-licensed project (`beichen-paper-bridge` is isolated in its own GPLv3 repository) with zero Mojang assets distributed in any repository or binary. Not an official Minecraft product; not approved by or associated with Mojang or Microsoft.</sub>
