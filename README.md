# Astro Hop

A one-tap space arcade game inspired by Flappy Bird. Tap to fire your rocket's thrusters and slip between the asteroid columns without hitting them or the ground.

<img src="screenshots/play.png" width="260" alt="Astro Hop gameplay: a cartoon rocket flying between asteroid columns">

## How to play

- **Tap anywhere** (or press **Space** / **↑** on a keyboard) to give the rocket a burst of thrust.
- Each pair of columns you pass scores one point.
- **P** or the pause button pauses the game. It also pauses itself when you switch apps.

### Power-ups

| Power-up | What it does |
| --- | --- |
| Shield (blue) | Absorbs one crash, then gives a moment of safety |
| Slow-mo (yellow clock) | Slows time for 5 seconds |

## Install it as an app

Astro Hop is a Progressive Web App, so it installs to the home screen and plays offline.

- **Android / Chrome / Edge:** tap **Install app** on the start screen, or use the browser menu's *Install app*.
- **iPhone / iPad (Safari):** tap **Share**, then **Add to Home Screen**.

## Project files

```
index.html             The whole game (HTML, CSS and canvas code in one file)
manifest.webmanifest   App name, colours, icons and screenshots for installing
sw.js                  Service worker that caches the game for offline play
icons/                 App icon (icon.svg is the master; PNGs are rendered from it)
screenshots/           Shown in the richer install dialog on Android
vercel.json            Caching and header rules for Vercel
```

No build step and no dependencies. The only outside request is the Fredoka font from Google Fonts, which the service worker caches after the first visit. If the font can't load, the game uses a system font.

## Run it locally

Service workers need a real server (not `file://`):

```bash
npx serve .
# or
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy to Vercel

1. In Vercel, choose **Add New → Project** and import this repository.
2. Framework preset: **Other**. Leave the build command empty and the output directory as the project root.
3. Click **Deploy**.

Or from the command line: `npx vercel` (preview) and `npx vercel --prod` (production).

## Updating the game

When you change `index.html` or any icon, bump `VERSION` in `sw.js` (for example `astro-hop-v2`) so installed copies pick up the new files.
