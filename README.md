# PIGEON-NET ’96 🐦

A single-project, pixel-art CRT course submission portal adapted from the supplied **PIGEON-NET ’96** HTML prototype. The old multi-project dashboard is replaced by one pigeon-themed assignment flow.

## Run locally

```bash
npm install
npm run dev
```

The dev server binds to `0.0.0.0` on port `5173`.

```bash
npm run build
npm run preview
```

The production build uses relative asset URLs and bundles the Press Start 2P and VT323 font files, so it can be hosted on GitHub Pages or another static host without external font requests.

## The submission flow

1. **Attach & fold** — upload a real file or use the mock `Lab4.pdf`, survive the pedantic rename button, and fold the paper corners in order.
2. **Bribe the pigeon** — feed Pigeon #404 five mess crumbs before the seagull steals them.
3. **Fly over the rented campus** — play the pixel pigeon flight game, dodge the hostel watchman and proctor drones, and reach the professor’s temporary cabin.
4. **Stamp & submit** — catch the runaway wax stamp before the simulated midnight deadline.

The portal includes a countdown, lives, hit tracking, procedural Web Audio feedback, a CRT scanline toggle, and a victory receipt. Every stage has a completion path; retry controls are available after a missed deadline.

## Stack

- HTML, CSS, and vanilla JavaScript
- Vite for development and static production builds
- Local Press Start 2P and VT323 font assets
- Canvas pixel-art flight game and Web Audio API sound effects
