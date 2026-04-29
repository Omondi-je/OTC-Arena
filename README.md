# OTC Arena — Omondi Titans Clash

A single-file gaming tournament hub with a brutalist, CRT-glitch aesthetic. Built with vanilla HTML, CSS, and JavaScript — no build step required.

**File:** `otc-arena-chaos.html`  
**Full name:** Omondi Titans Clash Arena  
**Est.:** 2026, System Version 2.4.1

---

## Overview

OTC Arena is a PS5 gaming community and tournament platform UI. It features a dark, aggressive design language — CRT scanlines, glitch effects, noise overlays, shake animations, and a Three.js animated hero background. All content (games, tournaments, leaderboard, clans) is statically defined in JavaScript data arrays and rendered dynamically into the DOM.

---

## Sections

| Section | ID | Description |
|---|---|---|
| Ticker (top) | — | Live scrolling marquee: active tournaments and alerts |
| Navigation | `.nav` | Fixed top bar with glitching logo and system status indicator |
| Hero | `#hero` | Full-screen intro with Three.js 3D background, typewriter subtitle, and CTA buttons |
| Games Arena | `#games` | Grid of 15 PS5 titles with tier badges |
| Tournament Hub | `#tournaments` | Table of active and upcoming tournaments with JOIN/PRE-REG buttons |
| Ticker (bottom) | — | Secondary scrolling marquee: leaderboard updates and patch notes |
| Leaderboard | `#leaderboard` | Top 10 ranked players with clan tags, points, and trend arrows |
| Community Clans | `#community` | Clan cards with member counts, wins, and join buttons |
| Arena Pass | `#membership` | Three-tier membership pricing (Recruit / Titan / Legend) |
| Footer | — | Links, copyright, system version |

---

## Data

All content lives in four JavaScript arrays near the bottom of the `<script>` block (~line 1140). Edit these to update the page without touching any HTML.

### `games` — 15 titles

Each entry: `{ name, genre, tier, players }`

Tier values: `"flagship"` | `"major"` | `"standard"`

Current roster: FC 26, Gran Turismo 7, Helldivers 2, Elden Ring, Spider-Man 2, FF VII Rebirth, Astro Bot, Ghost of Yōtei, Death Stranding 2, RE Requiem, Wolverine, Forza Horizon 5, AC Black Flag Resynced, Marathon, Pragmata.

### `tournaments` — 6 entries

Each entry: `{ name, game, prize, entrants, starts, status }`

Status values: `"live"` | `"upcoming"` — controls the status dot animation and button label (JOIN vs PRE-REG).

### `clans` — 6 clans

Each entry: `{ name, tag, members, wins }`

### `lbData` — 10 leaderboard entries

Each entry: `{ rank, name, clan, points, trend }`

Trend values: `"up"` | `"down"` | `"same"` — renders ↑, ↓, or − respectively. Ranks 1–3 receive gold/silver/bronze colour styling automatically.

---

## Visual Effects

| Effect | How it works |
|---|---|
| CRT scanlines | CSS `body::before` repeating gradient overlay |
| Vignette | CSS `body::after` radial gradient |
| Noise texture | Fixed SVG `feTurbulence` overlay at 4% opacity |
| Scanline bar | Animated horizontal cyan bar sweeping top to bottom |
| Glitch text | CSS `::before` / `::after` pseudo-elements with `clip-path` + offset animations (`glitch-1`, `glitch-2`) |
| Shake on hover/click | CSS `shake` keyframe animation triggered on hover and every button/card click |
| Typewriter | CSS `typewriter` + `blink-cursor` animations on the hero subtitle |
| Flicker | CSS `flicker` keyframe on status dots and live tournament indicators |
| Ticker tapes | CSS `ticker` keyframe infinite scroll, duplicated content for seamless looping |
| 3D hero background | Three.js: 60 rotating wireframe cone shards, 300 drifting particles, a pulsing grid floor, and camera jitter with mouse parallax |

---

## Tech Stack (portfolio itself)

| Dependency | Version | Purpose |
|---|---|---|
| [Three.js](https://threejs.org) | r128 | 3D hero scene |
| [GSAP](https://gsap.com) | 3.12.2 | Imported but available for additional animation |
| [Google Fonts](https://fonts.google.com) | — | Orbitron, Share Tech Mono, Black Ops One, Chakra Petch |

No npm, no bundler. Everything loaded via CDN.

---

## Color Palette

| Variable | Value | Used for |
|---|---|---|
| `--void` | `#050508` | Background |
| `--blood` | `#ff1a1a` | Primary accent — borders, badges, buttons |
| `--warning` | `#ffcc00` | Prize amounts, leaderboard points, top ticker |
| `--emergency` | `#00f0ff` | Cyan accent — scan bar, status text, clan stats |
| `--bone` | `#e8e8e8` | Primary text |
| `--ash` | `#6b6b7b` | Secondary/muted text |

---

## Membership Tiers

| Tier | Price | Highlights |
|---|---|---|
| Recruit | Free | Game access, casual matchmaking, basic profile |
| Titan ⭐ | $9.99/mo | + Tournament entry, ranked play, clan creation, badges |
| Legend | $19.99/mo | + VIP tournaments, custom themes, coach sessions, merch discounts |

---

## Usage

Open the file directly in any modern browser — no server required:

```bash
open otc-arena-chaos.html
```

---

## Customisation

To update content, edit the four data arrays in the `<script>` block:

- Add a game → push an object to the `games` array
- Change a tournament status → update `status: "live"` / `"upcoming"`
- Update leaderboard → edit `lbData` (rank colours apply automatically for top 3)
- Add/remove clans → edit the `clans` array

To change the colour scheme, update the CSS variables in `:root` at the top of the `<style>` block.

---

## Browser Support

Requires a modern browser with support for WebGL (Three.js hero), CSS `clip-path`, and CSS custom properties. Nav links are hidden on mobile (`max-width: 768px`); tournament and leaderboard tables collapse to simplified single-column layouts.
