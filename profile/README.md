<p align="center">
  <a href="https://blazium.app">
    <img src="banner.png" width="100%" alt="Blazium Games: the Blazium Engine editor and the Blazium Games store">
  </a>
</p>

<p align="center">
  <a href="https://blazium.app/download"><b>Download the engine</b></a> ·
  <a href="https://blazium.games"><b>Blazium Games</b></a> ·
  <a href="https://docs.blazium.app">Engine docs</a> ·
  <a href="https://docs.blazium.games">Platform docs</a> ·
  <a href="https://blazium.app/chat">Discord</a> ·
  <a href="https://x.com/BlaziumGames">X</a> ·
  <a href="https://blazium.games/support">Support</a>
</p>

Blazium Games builds two products that work well together but don't depend on each other:

- **[Blazium Engine](https://blazium.app)** is a free, open-source 2D and 3D game engine, forked from [Godot](https://godotengine.org). It's MIT licensed, with no royalty, no seat fee and no revenue threshold.
- **[Blazium Games](https://blazium.games)** is an indie game store and hosted backend, where people play and publish games, applications, mods and assets. A game there doesn't have to be made with the engine: it also works with Godot, Unity, Unreal, Phaser and others.

## Blazium Engine

**[blazium-games/blazium](https://github.com/blazium-games/blazium)** has two engine lines. They are not interchangeable:

| Branch | Based on | Releases | Use it for |
|---|---|---|---|
| [`blazium_4.8`](https://github.com/blazium-games/blazium/tree/blazium_4.8) | Godot 4.8 | 0.9.x (newest: 0.9.83) | New projects. Hub, the CLI, the crash reporter and the agent skills track this line. |
| [`blazium-dev`](https://github.com/blazium-games/blazium/tree/blazium-dev) | Godot 4.3 | 0.6.x | Projects that stay on the Godot 4.3 base. |

Blazium adds **50+ first-party modules** on top of Godot, and each one has its own public test project that runs headless with the engine's Autowork framework:

| | Modules |
|---|---|
| **Editor and AI agents** | MCP server in the editor, Agent Client Protocol, Remote Control, real-time multi-user editing, ColdStorage version control, Asset Tags, Semantic Search |
| **AI in games** | AI Context, AI Controller, GOAP, llama.cpp, sherpa-onnx speech |
| **Networking and live ops** | ENet server, HTTP server, OpenSSL TLS, Socket.IO, RCON, Warcry voice, Twitch, Kick, OBS, IRC, Crowd Control |
| **Stores and platforms** | Steamworks, Discord Social SDK, Microsoft GDK, Blazium Games SDK, web portals, JWT |
| **Data and content** | SQLite, JSON, CSV, INI, DotENV, Tiled, TrenchBroom, GIF, Luau, big numbers |
| **Export targets** | Windows screensaver, live wallpaper, Interactive DVD, disc autorun; N64, PS1 and PS2 on [`feat/console-exports`](https://github.com/blazium-games/blazium/tree/feat/console-exports) |
| **Quality and safety** | Autowork testing, crash reporter, analytics, anticheat, build watermarking |

Every module has a recorded test run in the **[video catalog](https://github.com/blazium-games/blazium-assets/tree/main/Marketing/Videos)**. The engine README lists each module with a link to its test project.

### Tools around the engine

| Repo | What it does |
|---|---|
| [blazium-hub](https://github.com/blazium-games/blazium-hub) | Desktop Hub: installs editors and templates, opens projects, starters and engine news. |
| [blazium-cli](https://github.com/blazium-games/blazium-cli) | `blazium-cli install 0.9.83` and more: editors, templates, projects, remote control, Steam and itch.io deploys. |
| [blazium-toolchain](https://github.com/blazium-games/blazium-toolchain) | Fetches console compilers and builds PS1, PS2, N64 and Interactive DVD products. |
| [blazium_crash_reporter](https://github.com/blazium-games/blazium_crash_reporter) | Shows a crash's dump and details, and uploads only after the user confirms. |
| [blazium-skills](https://github.com/blazium-games/blazium-skills) · [blazium-subagents](https://github.com/blazium-games/blazium-subagents) | Agent skills and specialist agents for Claude, Cursor and Codex. |
| [setup-blazium-engine](https://github.com/blazium-games/setup-blazium-engine) · [setup-blazium-cli](https://github.com/blazium-games/setup-blazium-cli) · [export-blazium-game](https://github.com/blazium-games/export-blazium-game) · [deploy-blazium-game](https://github.com/blazium-games/deploy-blazium-game) | GitHub Actions to install the engine, export a game for every platform and deploy it. |
| [blazium-cpp](https://github.com/blazium-games/blazium-cpp) | C++ bindings for the Blazium script API. |
| [blazium-docs](https://github.com/blazium-games/blazium-docs) · [blazium.app](https://github.com/blazium-games/blazium.app) · [articles](https://github.com/blazium-games/articles) | Engine documentation, the website, and its articles. |
| [blazium-assets](https://github.com/blazium-games/blazium-assets) | Brand kit, logos, colors and the marketing video library. |

## Blazium Games

[Blazium Games](https://blazium.games) is an indie game store and hosted backend, operated by Divine Games, Inc. One account does both jobs: turning on developer mode means accepting the developer terms, not applying and waiting for a curator. It's free to start.

- **Players** browse, keep a library, follow friends, write reviews, buy or donate, redeem keys, and play clean stable web builds in the browser. The [desktop launcher](https://github.com/blazium-games/games_launcher) runs on Windows and Linux.
- **Publishers** host a store page, ship builds on stable, beta, dev and custom channels, and get crash reports, bug tickets, analytics, key pools and multiplayer on the same page. Every build is virus-scanned before players can install it. Earnings cash out through Stripe Connect.
- **Agents** use two MCP servers at [mcp.blazium.games](https://mcp.blazium.games): a developer server for pages, builds, analytics, crashes, tickets, reviews and keys, and a player server that can buy within a spending limit set on the website. Blazium Games does not host a model.

Site: [blazium.games](https://blazium.games) · Docs: [docs.blazium.games](https://docs.blazium.games) · Status: [status.blazium.games](https://status.blazium.games)

## Get involved

- Chat with the community on [Discord](https://blazium.app/chat), and follow [@BlaziumGames on X](https://x.com/BlaziumGames).
- Read the [blog](https://blazium.app/blog) and the engine's [IndieDB page](https://www.indiedb.com/engines/blazium-engine).
- Report a bug or ask for help in **[support](https://github.com/blazium-games/support)**, the shared issue tracker for every Blazium project, or at [blazium.games/support](https://blazium.games/support).
- Contributions are welcome. Engine pull requests target `blazium-dev` first (fixes are carried to `blazium_4.8` as needed), and the [contributing guide](https://github.com/blazium-games/.github/blob/main/CONTRIBUTING.md) explains how.
