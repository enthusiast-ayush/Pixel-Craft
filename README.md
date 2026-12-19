# MIT's Laughing Circle — Pixel Ragebait Edition

A retro 8-bit/16-bit pixel-art college comedy-club audition website packed with chaotic UX jokes, meme sound effects, and a Backstage Committee HQ dashboard. Runs 100% in the browser using `localStorage` demo storage (no database or backend setup required).

## Features
- **Pixel-Art Arcade Aesthetic**: Crisp `Press Start 2P`, `Silkscreen`, and `VT323` typography, stepped pixel borders, hard offset drop shadows, twinkling marquee bulbs, CRT scanlines, spotlight cones, and custom inline pixel-art SVG sprites.
- **One-Detail-at-a-Time Flow + 7-Second Fluctuating Loader**: Every single detail (`Full Name`, `PRN`, `Email`, `Branch`, `Division`, `Academic Era`, `Stage Name`, `Comedy Style`, `One-Liner`) has its own `CONTINUE ▶` button followed by a 7-second fluctuating loading screen (`2%–99%`) with personalized roasts (e.g., *"Such an annoying name."*) and live countdown timer.
- **Multiple Cursor Burst Swarm**: Clicking buttons bursts a swarm of 12 colorful pixel cursors (`P2`/`P3`/`CPU`/`MOD`/`BOT`) with click rings.
- **PRN Horizontal Range Slider**: Choose your 10-digit PRN (`0000000000`–`9999999999`) with a single horizontal slider (*"the no. your attendance shows low score for"*).
- **Silent Auto-Correct Sabotage**: Typing `passionate`, `teamwork`, or `learn` silently replaces them with `mildly tolerant`, `doing all the work myself`, or `sleep` (preserving capitalization).
- **Ragebaiting Hint Text & Live Pixel Critic**: Every field roasts you with deadpan hints, placeholders, and live reactions.
- **Serious-Face Pixel CAPTCHA**: *"Select all people laughing at your jokes"* with a 3×3 grid of 9 completely deadpan/unimpressed faces.
- **Magnetic Cursor-Repelling Submit Button**: Actively pushes itself away from your mouse inside the Boss Fight arena until its stamina runs out.
- **Synthesized Meme SFX**: Offline Web Audio API effects (**Vine Boom**, **Bruh**, **Sad Trombone**, **MLG Airhorn**, **Bonk**, **Windows Error Ding**, **Boing**) with a header mute toggle and flashing SFX pill.
- **Stage Clear Receipt**: Pixel confetti burst, copyable Application ID, and downloadable PNG Audition Pass rendered on `<canvas>`.
- **Committee HQ (Backstage Demo Admin)**: Pre-seeded with 3 sample applicants, status pipeline, search/filters, masked PRN reveal toggle, joke preview modal, delete/reset, and CSV export.

## Demo Admin Login
- Email: `admin@mitscomedy.edu`
- Password: `laughcircle2026`
*(Also available via the one-click **Fill Demo Login** button.)*

## Run Locally
```bash
npm install
npm run dev
```

## Build for Production
```bash
npm run build
```

> **Note:** Frontend-only demo backed by `localStorage`. Do not enter real student personal information or real passwords.
