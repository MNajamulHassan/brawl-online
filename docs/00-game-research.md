# 00 · Game Research

Research done before planning and development: where this kind of game comes from, its rules, the mechanics players expect, the logic behind them, and the animations that make it feel good.

## 1. Background: the top-down arena shooter

Maze Brawl belongs to the **top-down arena shooter** genre: players see the arena from above, move in two dimensions and aim independently of where they walk.

| Era | Milestone | What it contributed |
|---|---|---|
| 1980s arcade | *Robotron*-style twin-stick shooters | Two inputs: one for movement, one for aim. This is still the core control scheme |
| 1990s–2000s | Top-down shooters on PC and console | Pick-ups, limited-ammo weapons, short rounds |
| 2010s browser era | `.io` browser games | Instant play from a link: no install, no account, matchmaking in seconds |
| 2016 onwards | Mobile arena brawlers | Virtual twin sticks on touch screens, 2–3 minute matches, crossplay |
| Recent | "Survivor-like" roguelites | Level-up drafts where you pick 1 of 3 upgrades that stack into a build |

**Takeaways that shaped the design:**
1. Players expect to be **in a match within seconds** of opening the link, so the lobby has one large *Quick play* button.
2. **Crossplay** between phone and PC is expected now, so the controls had to map cleanly to twin virtual sticks.
3. **Short rounds with a visible goal** (first to N eliminations) keep sessions snackable.
4. A **level-up draft** adds variety to each round without needing accounts or persistent progression.
5. Browser multiplayer games are easy to cheat in if the client is trusted, so the server must be **authoritative**.

## 2. Rules

| Rule | Deathmatch | Team deathmatch | Bot waves |
|---|---|---|---|
| Goal | First to **15** eliminations | First team to **30** | Survive as many waves as possible |
| Teams | Free-for-all | 2 teams; party members are kept together | All players vs bots (co-op) |
| On elimination | Respawn after a short delay | A teammate can **revive** you, otherwise you respawn | Revive or wait for the next wave |
| Timer | Round ends on score limit or timer | Same | Ends when everyone is down |

Shared rules:
- Everyone spawns with an **infinite-ammo pistol**. Stronger weapons spawn on the map with a single magazine.
- **Crates** break when shot and drop weapons, XP orbs, health or armour, then respawn on a timer.
- **XP** comes from damage, kills, assists, crates and orbs. Each level-up offers **3 random skills**; levels reset every round.
- Empty slots can be filled by **bots** so a match is always playable.

## 3. Gameplay mechanics

### Weapons (from `shared/balance.js`)

| Weapon | Damage | Fire interval | Magazine | Special |
|---|---|---|---|---|
| Pistol | 18 | 0.28 s | ∞ | Accurate default sidearm |
| Assault rifle | 12 | 0.095 s | 30 | High fire rate, more spread |
| Shotgun | 11 × 7 pellets | 0.75 s | 6 | Wide spread, short range |
| RPG | 95 (blast) | 1 s | 2 | Splash radius 100, rocket travels slower |
| Grenades | 90 (blast) | 0.7 s | 3 | 1.15 s fuse; throw distance = cursor or thumb distance |

### Skills
15 skills in three kinds: **passives** (e.g. *Swift* +10% speed, *Regen*, *Life steal*), **weapon mods** (spread, ricochet-style changes) and **E-key actives** (e.g. *Shield bubble*: block all damage for 2.5 s, 12 s cooldown). Skills can stack up to 3 times, which is what turns a draft into a build.

### Maps
**Fields** (hedge maze in open grass) and **Streets** (city blocks with parked cars). Both are **mirrored** so neither spawn side has an advantage.

## 4. Logic

| Concern | Approach chosen | Why |
|---|---|---|
| Who decides hits and health? | **Authoritative Node.js server**. Clients only send inputs | A modified client cannot give itself extra health or speed |
| Simulation | Fixed timestep at **30 Hz**; snapshots sent at **15 Hz** | Deterministic physics; bandwidth stays low on mobile data |
| Feeling responsive despite latency | **Client-side prediction** + reconciliation for your own player | Your movement responds instantly, and the server corrects it if needed |
| Other players | **Interpolation** between the last two snapshots | Smooth motion even at 15 Hz |
| Collision | Circle vs tile-grid and circle vs circle (`shared/physics.js`, shared by server and client) | Same maths on both sides, so prediction matches the server |
| Bot AI | **Line of sight** to pick a target; **BFS pathfinding** on the tile grid to chase or reach loot; revive teammates | Simple, cheap, and readable as "smart enough" |
| Level-up draft | Weighted random pick of 3 skills, excluding maxed-out ones | Always a meaningful choice |
| Abuse protection | Input validation, rate limiting (token bucket), payload size limits | Keeps the server stable |

## 5. Animations and game feel

| Effect | How it works | Purpose |
|---|---|---|
| Screen shake | "Trauma" value that decays over time; offset ∝ trauma² (`public/js/fx.js`) | Makes hits and explosions feel heavy; can be turned off in settings |
| Muzzle flash and tracers | Short-lived bright shapes at the barrel and along the bullet path | Shows who is shooting and where from |
| Floating damage numbers | Numbers rise and fade above the target | Instant feedback on damage dealt |
| Explosions and particles | Particle bursts scaled by the *Graphics quality* setting | Spectacle without hurting low-end phones |
| Kill confirmation | Sound and kill-feed entry | Clear reward moment |
| Smooth movement | Interpolation of remote players; camera follows the local player | No jitter at a 15 Hz snapshot rate |
| Synthesised sound | Web Audio oscillators, no audio files | Tiny download, works offline |

All animation is presentation-only: it never changes game state, so it can be reduced or switched off without affecting fairness.

## 6. Conclusion

The research produced the requirements in [02-requirements.md](02-requirements.md) and the architecture in [03-system-design.md](03-system-design.md): instant browser play, twin-stick crossplay, short rounds, a skill draft, and an authoritative server so the game stays fair.
