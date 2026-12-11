# 09 · UI/UX Design (Figma)

**Figma design file:** <https://www.figma.com/design/EQYBNGig9Nqq831ED5Q1uJ>
**User flow (FigJam):** <https://www.figma.com/board/F6xqKybpliU0w88oPY5m3W>

The design moved from **user flow → low-fidelity wireframes → design system → high-fidelity screens**, and the implementation in `public/` follows the high-fidelity screens.

| Figma page | Contents |
|---|---|
| 01 · Design system | Colour variables, text styles, components (buttons, segmented control, HUD pill) |
| 02 · Screens | Lobby, in-game HUD (desktop), level-up skill draft, match end, settings, in-game HUD (mobile) |
| 03 · Flows & wireframes | Low-fidelity wireframes of the lobby, desktop HUD and mobile HUD, with design rationale |

## 1. User flow

![User flow](design/user-flow.svg)

Key decision: from opening the link, a returning player is **one click** from a match (*Quick play*). New players are offered a 1-minute tutorial that they can skip.

## 2. Wireframes

| Lobby | Desktop HUD |
|---|---|
| ![](design/wireframe-lobby.png) | ![](design/wireframe-hud.png) |

![Mobile HUD wireframe](design/wireframe-mobile.png)

## 3. Design system

![Design system](design/00-design-system.png)

| Token | Value | Used for |
|---|---|---|
| `bg/base` | `#0B100D` | Page background |
| `bg/panel` | `#111914` | Cards, modals |
| `text/primary` / `text/muted` | `#F2F7EC` / `#9DAC9D` | Body text / secondary text |
| `brand/lime` | `#C6F432` | Primary actions, selected state, your player ring |
| `brand/orange` | `#FF7B3A` | The single most important CTA (*Quick play*) and active skills |
| `status/red` / `status/blue` | `#FF5A4E` / `#4EA3FF` | Health, team colours |

Type: **Russo One** (display, all-caps headings, HUD numbers) and **Rubik** (body, labels, buttons).

## 4. High-fidelity screens

### Lobby
![Lobby](design/01-lobby.png)

### In-game HUD — desktop
![HUD desktop](design/02-hud-desktop.png)

### Level-up skill draft
![Skill draft](design/03-skill-draft.png)

### Match end
![Match end](design/04-match-end.png)

### Settings
![Settings](design/05-settings.png)

### In-game HUD — mobile (landscape)
![HUD mobile](design/06-hud-mobile.png)

## 5. UI/UX principles applied

| Principle | Where |
|---|---|
| **Fitts's law**: important targets are big and close | *Quick play* is the largest button; mobile sticks sit under the thumbs |
| **Visual hierarchy** with one accent | Lime marks the primary action and selection; orange is used once, for *Quick play* |
| **Edges for HUD, centre for play** | Score and timer at the top, health and ammo at the bottom, nothing in the middle of the arena |
| **Recognition over recall** | Controls listed on the fighter card; key hints (`Tab`, `E`, `1 2 3`) printed on the UI |
| **Feedback** | Kill feed, damage numbers, screen shake, level-up overlay, online status dot |
| **Consistency** | Same components (segments, pills, buttons) across lobby, settings and match end |
| **Accessibility** | High-contrast dark theme, colour-blind team palette option, UI scale, rebindable keys, reduced screen shake, touch layout editor |
| **Error prevention** | Match codes are fixed-length and validated; the game shows a connecting/offline screen instead of failing silently |
