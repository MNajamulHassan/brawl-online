# 🎯 Maze Brawl: real-time multiplayer arena shooter in the browser

**Open a link and you're in a match. Phones and PCs play in the same arena.** It's a top-down shooter with three modes, bots, loot crates and a level-up skill draft, all running on an **authoritative Node.js server** with client-side prediction, so it feels instant and can't be cheated from the browser.

<p align="center">
  <img alt="Node 20+" src="https://img.shields.io/badge/node-20%2B-C6F432?style=for-the-badge&logo=nodedotjs&logoColor=0B100D&labelColor=0B100D">
  &nbsp;
  <img alt="Socket.IO" src="https://img.shields.io/badge/socket.io-realtime-C6F432?style=for-the-badge&logo=socketdotio&logoColor=white&labelColor=0B100D">
  &nbsp;
  <a href="https://github.com/MNajamulHassan/brawl-online/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/MNajamulHassan/brawl-online/ci.yml?branch=main&style=for-the-badge&label=84%20tests&labelColor=0B100D&color=C6F432"></a>
  &nbsp;
  <a href="https://www.figma.com/design/EQYBNGig9Nqq831ED5Q1uJ"><img alt="Designed in Figma" src="https://img.shields.io/badge/designed%20in-Figma-FF7B3A?style=for-the-badge&logo=figma&logoColor=white&labelColor=0B100D"></a>
  &nbsp;
  <a href="LICENSE"><img alt="MIT licence" src="https://img.shields.io/badge/licence-MIT-FF7B3A?style=for-the-badge&labelColor=0B100D"></a>
</p>

<p align="center"><a href="https://brawl-online-production-911c24d1.up.railway.app/"><b>▶ Play it live</b></a> · runs in any browser, phone or PC</p>

![Maze Brawl lobby: mode select, quick play, match code and fighter customisation](docs/screenshots/lobby.png)

<table>
<tr>
<td><img src="docs/design/02-hud-desktop.png" alt="In-game HUD design: score, timer, kill feed, health, XP and weapon panel"></td>
<td><img src="docs/design/03-skill-draft.png" alt="Level-up skill draft: pick one of three skills"></td>
<td><img src="docs/design/06-hud-mobile.png" alt="Mobile HUD with twin virtual thumbsticks"></td>
</tr>
<tr align="center"><td><b>HUD</b> · desktop</td><td><b>Skill draft</b> on level-up</td><td><b>Mobile</b> · twin sticks</td></tr>
</table>

## Why Maze Brawl

| | |
|---|---|
| ⚡ **Instant play** | No install, no account. *Quick play* puts you in a match in one click; bots fill empty slots |
| 📱 **True crossplay** | Keyboard and mouse on PC, twin virtual thumbsticks on touch screens, same match |
| 🛡️ **Cheat-resistant netcode** | Server-authoritative 30 Hz simulation, 15 Hz snapshots, prediction and reconciliation, interpolation |
| 🧬 **Builds, not grinding** | Every level-up drafts 3 of 15 skills that stack, and levels reset each round |
| 🤖 **Smart bots** | Line-of-sight targeting, BFS pathfinding, and they revive teammates |
| 🎨 **Designed first** | Full UI/UX in [Figma](https://www.figma.com/design/EQYBNGig9Nqq831ED5Q1uJ): design system, wireframes, user flow |
| 🧪 **Engineered properly** | 84 automated tests, full SDLC documentation, Docker image, CI |

## Features in detail

| Area | What it does |
|---|---|
| Lobby | Player name, colour and hat; public match list; Quick play; join by 5-character code; create public or private matches |
| Modes | Deathmatch (first to 15), Team deathmatch (first team to 30, with team revives and party teams) and **Bot waves** (co-op survival against ever-tougher bot waves) |
| Progression | XP from damage, kills, assists, crates and orbs; every level-up drafts 3 random skills (15 passives, weapon mods and E-key actives) that stack into builds; resets each round |
| Loot crates | Breakable crates drop weapons, XP orbs, health and armour, and respawn on a timer |
| Game feel | Screen shake, floating damage numbers, synthesised sounds, muzzle flash, kill confirmation |
| Live balancing | Every number in `shared/balance.js`; per-weapon and per-skill stats (damage, kills, pick rate, win rate) via admin-only `GET /api/balance`; [BALANCE_CHANGELOG.md](BALANCE_CHANGELOG.md) |
| Maps | **Fields** (hedge maze in open grass) and **Streets** (city blocks and parked cars), both mirrored for fairness |
| Weapons | Pistol with infinite ammo; assault rifle, shotgun, RPG and grenades spawn on the map with one magazine |
| Bots | Server-side AI fills empty slots and powers single-player practice |
| Crossplay | Keyboard + mouse on PC, twin virtual thumbsticks on touch screens |
| Settings | Audio, graphics, gameplay and fully rebindable controls (primary + alternate keys), touch layout editor, colour-blind team colours, UI scale; saved in the browser |
| Onboarding | First-visit welcome, a replayable offline tutorial, How to play, loading/offline screen, About |
| Netcode | 30 Hz server simulation, 15 Hz snapshots, client-side prediction with reconciliation, interpolation of other players |
| Ops | `/healthz` endpoint, structured JSON logs, rate limiting, input validation, graceful shutdown, Docker image, CI |

## Quick start

```bash
git clone https://github.com/MNajamulHassan/brawl-online.git
cd brawl-online
npm install
npm start              # http://localhost:3000
npm test               # 84 automated tests
```

Open the URL in two browser windows (or a phone on the same Wi-Fi using your computer's IP address) to play against yourself.

## Project structure

```
maze-brawl/
├── server/
│   ├── index.js              # HTTP + Socket.IO bootstrap, fixed-timestep game loop
│   ├── config.js             # environment configuration
│   ├── logger.js             # structured JSON logger
│   ├── net/socketHandlers.js # socket events → room manager (validation, rate limits)
│   └── game/
│       ├── Room.js           # authoritative match simulation
│       ├── RoomManager.js    # create / join / quick play / cleanup
│       ├── BotBrain.js       # bot AI (line of sight + BFS pathfinding, revives teammates)
│       ├── Skills.js         # skill draft and skill maths
│       ├── WaveDirector.js   # Bot waves co-op mode
│       ├── BalanceStats.js   # per-weapon / per-skill balance statistics
│       ├── validation.js     # sanitises every client payload
│       └── RateLimiter.js    # token bucket
├── shared/                   # code used by BOTH server and browser
│   ├── constants.js          # engine constants, modes
│   ├── balance.js            # ALL balance numbers: weapons, skills, XP, crates, revives, waves
│   ├── maps.js               # map layouts
│   └── physics.js            # collision, movement, pathfinding
├── public/                   # static client
│   ├── index.html
│   ├── css/style.css
│   └── js/ (main, input, renderer, ui, fx, settings, settingsUI, help, tutorial)
├── tests/                    # node:test suites
├── docs/                     # SDLC documentation
├── Dockerfile · render.yaml · .github/workflows/ci.yml
```

## Documentation (SDLC)

| Phase | Document |
|---|---|
| Research | [00 Game research](docs/00-game-research.md) |
| Planning | [01 Project plan](docs/01-project-plan.md) |
| Requirements | [02 Software requirements specification](docs/02-requirements.md) |
| Design | [03 System design](docs/03-system-design.md) · [04 API reference](docs/04-api-reference.md) · [09 UI/UX design (Figma)](docs/09-ui-ux-design.md) |
| Testing | [05 Test plan and report](docs/05-testing.md) |
| Deployment | [06 Deployment guide](docs/06-deployment.md) |
| Operation | [07 User guide](docs/07-user-guide.md) |
| Maintenance | [08 Maintenance and roadmap](docs/08-maintenance.md) · [CHANGELOG](CHANGELOG.md) |

## Tech stack

Node.js 20+, Express 4, Socket.IO 4, HTML5 Canvas, vanilla ES modules (no build step), `node:test`.

## License

MIT © Muhammad Najam-ul-Hassan. If you enjoyed a match, a ⭐ helps other players find it.
