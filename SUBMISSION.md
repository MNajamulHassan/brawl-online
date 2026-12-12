# Assignment 3 — Maze Brawl: SDLC submission

**Student:** Muhammad Najam-ul-Hassan · BS Software Engineering, 5th semester
**Project:** Maze Brawl, a real-time multiplayer top-down arena shooter that runs in the browser (Node.js + Socket.IO + Canvas)
**Repository:** <https://github.com/MNajamulHassan/brawl-online>
**Figma:** <https://www.figma.com/design/EQYBNGig9Nqq831ED5Q1uJ> · **User flow (FigJam):** <https://www.figma.com/board/F6xqKybpliU0w88oPY5m3W>

**Play it live:** <https://brawl-online-production-911c24d1.up.railway.app>

**Project report (PDF):** [Maze Brawl - Project Report.pdf](<Maze Brawl - Project Report.pdf>)

## Where each SDLC phase is documented

| Phase | Artifact |
|---|---|
| Research (background, rules, mechanics, logic, animations) | [docs/00-game-research.md](docs/00-game-research.md) |
| 1. Planning | [docs/01-project-plan.md](docs/01-project-plan.md) |
| 2. Requirements analysis | [docs/02-requirements.md](docs/02-requirements.md) |
| 3. Design: UI/UX | [docs/09-ui-ux-design.md](docs/09-ui-ux-design.md) + Figma file, exported to [docs/design/](docs/design/) |
| 3. Design: system architecture | [docs/03-system-design.md](docs/03-system-design.md), [docs/04-api-reference.md](docs/04-api-reference.md) |
| 4. Implementation | `server/` (authoritative game server), `shared/` (physics, maps, balance), `public/` (client) |
| 5. Testing | [docs/05-testing.md](docs/05-testing.md); run with `npm test` |
| 6. Deployment | [docs/06-deployment.md](docs/06-deployment.md), `Dockerfile` |
| 7. Operation / user guide | [docs/07-user-guide.md](docs/07-user-guide.md) |
| 8. Maintenance | [docs/08-maintenance.md](docs/08-maintenance.md), [CHANGELOG.md](CHANGELOG.md), [BALANCE_CHANGELOG.md](BALANCE_CHANGELOG.md) |

## Run it

```bash
npm install
npm start      # http://localhost:3000
npm test
```
