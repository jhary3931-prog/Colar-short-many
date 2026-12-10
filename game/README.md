# Color Sort Mania – Animal Edition

A mobile-first, 100% offline casual puzzle game built with React, TypeScript, Vite, Tailwind CSS, HTML5 Canvas 2D, and Web Audio API. Every colored ball is replaced with glossy 3D cartoon animals across four distinct game modes and 20 collectible skins.

## Features

- **12 Hand-Crafted 3D Cartoon Animals (Canvas 2D)**: Cute Panda, Baby Lion, White Rabbit, Orange Fox, Cute Cat, Baby Bear, Green Frog, Penguin, Koala, Monkey, Baby Deer, and Elephant—drawn locally with specular highlights, blinking eyes, expressions, and optional color-blind shape emblems.
- **4 Game Modes (1,000 Levels Each)**:
  - **Classic Animal Sort**: Tap to pick up an animal and sort 4 identical species into each tube.
  - **Animal Water Sort**: Tilt flasks to pour colorful liquid layers with floating animal characters inside.
  - **Mystery Animal Sort**: Only the top animal in each tube is visible initially; hidden animals flip and pop open as you clear space.
  - **Animal Time Rush**: 60s countdown clock with `+3s` bonuses and combo streaks per completed tube, plus Retry and `+15s` rewarded continue.
- **20 Collectible Skins (5 per Mode)**:
  - *Classic*: Glossy Animal Glass (Free), Candy Animal World (300), Jungle Friends (450), Royal Animal Kingdom (600), Pastel Dream Animals (800).
  - *Water Sort*: Neon Animal Lab (Free), Fresh Juice Animals (300), Underwater Friends (450), Tropical Paradise (600), Crystal Ocean (800).
  - *Mystery*: Royal Animal Gems (Free), Galaxy Animal Orbs (300), Enchanted Forest (450), Magic Shadow Animals (600), Crystal Fantasy (800).
  - *Time Rush*: Arcade Animal Neon (Free), Golden Animal Rush (300), Cyber Jungle (450), Rainbow Arcade (600), Diamond Animal World (800).
- **Deterministic Seeded Levels + Built-In Solver**: Canonical-hashed best-first solver verifies solvability and powers in-game hints.
- **100% Offline**: Zero external APIs, fonts, CDNs, or remote assets. Procedural Web Audio API sound effects and optional background music (OFF by default), plus `navigator.vibrate` haptics.
- **Local Persistence**: Saved under `localStorage` key `csm_save_v1` with safe corruption recovery.

## Project Structure

- `config.ts` — Central configuration (`GAME_NAME`, `PRIVACY_URL`, `ITEM_COLORS`, `ANIMAL_TYPES`, `DIFFICULTY_TABLE`, `COIN_PRICES`, `SKIN_CONFIG`, `AD_DEFAULTS`)
- `src/types.ts` — Core TypeScript interfaces
- `src/game/solver.ts` — Canonical state hashing, best-first solver, move rules, and hint finder
- `src/game/levelGenerator.ts` — Seeded PRNG level generator for levels 1–1000 per mode
- `src/graphics/animalRenderer.ts` — Canvas 2D 3D cartoon animal & liquid character renderer
- `src/graphics/tubeRenderer.ts` — Skin backgrounds, particles, tube containers, pouring streams, and bursts
- `src/audio/soundEngine.ts` — Web Audio API sound synthesis, optional music loop, and haptics
- `src/storage/saveSystem.ts` — `csm_save_v1` save/load and daily reward helpers
- `src/bridge/gameBridge.ts` — `window.GameBridge` Android WebView contract & browser preview mock
- `src/components/` — Splash, Home, Level Select, Skin Select, Game Canvas, Game Screen, and Modals

## Android WebView `window.GameBridge` Contract

If `window.GameBridge` is injected by an Android WebView host before app boot, the game uses it directly; otherwise, a browser preview mock bridge is attached automatically.

Supported interface:
- `isNative: boolean`
- `config: { adsEnabled, interstitialEvery, interstitialMinGapSec, firstInterstitialLevel }`
- `showBanner(): void`
- `hideBanner(): void`
- `showInterstitial(): Promise<boolean>`
- `showRewarded(): Promise<boolean>`
- `exitApp(): void`

Supported window events:
- `gamebridge:back` — Hardware back button navigation / pause / exit
- `gamebridge:pause` — Pauses active gameplay
- `gamebridge:resume` — Resumes audio context settings
- `gamebridge:banner` — Updates banner visibility offset (`{ detail: { visible } }`)

## Commands

```bash
npm install
npm run dev       # Start local Vite dev server on port 3000
npm run lint      # TypeScript typecheck
npm run build     # Production offline bundle in dist/
```
