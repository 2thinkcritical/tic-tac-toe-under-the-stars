# Tic-Tac-Toe Under the Stars

[![CI](https://github.com/2thinkcritical/tic-tac-toe-under-the-stars/actions/workflows/ci.yml/badge.svg)](https://github.com/2thinkcritical/tic-tac-toe-under-the-stars/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**[Play it live](https://2thinkcritical.github.io/tic-tac-toe-under-the-stars/)**

Play X against a beatable computer on a rotating cube under a starry sky. There is no framework and no build step: just ES modules and the Canvas 2D API.

![A round in progress: neon X and O marks on a violet cube; behind it, a girl sits by a lake under the Milky Way](docs/preview.jpg)

## Play locally

```sh
git clone https://github.com/2thinkcritical/tic-tac-toe-under-the-stars.git
cd tic-tac-toe-under-the-stars
python3 -m http.server 8080 --bind 127.0.0.1 --directory docs
```

Open http://127.0.0.1:8080. Click or tap an empty square, or Tab to the board and use the arrow keys; Enter and Space place your X. **New game** starts a fresh round and the score counts wins for the session. Sound is on by default. If the browser blocks autoplay, the first click or tap starts the music. Use the speaker button to mute the music and move sounds. The game respects your system's reduced-motion setting.

The computer always takes a winning move or blocks yours, except when it deliberately slips: 30% of its moves are random, and it misses some wins and blocks on purpose, so it can be beaten.

## How it works

| Path | Responsibility |
| --- | --- |
| `docs/game.js` | Board controls, status announcements, turn scheduling, score and resets |
| `docs/rules.js` | Pure round transitions, winning lines and the computer opponent |
| `docs/geometry.js` | 3D rotation, 2D projection and the matching transform for the HTML grid |
| `docs/scene.js` | High-DPI Canvas rendering and animation of the cube |
| `docs/sky.js` | Animated layer over the illustration: twinkling and shooting stars |
| `docs/background.webp` | Background illustration at full resolution, lossless, with a JPEG fallback |
| `docs/audio.js` | Background music with fades and a synthesized click (Web Audio) |
| `docs/music.m4a` | Background track, made with [Suno](https://suno.com) |
| `docs/dom.js` | Typed lookup of required elements |
| `docs/fonts/` | Self-hosted Fredoka and Nunito variable fonts (SIL Open Font License) |

The front face is drawn in Canvas. An invisible HTML grid of buttons follows the same projection, so mouse, touch and keyboard all use the same nine accessible targets. The move click is synthesized in the browser; volume runs through a Web Audio gain node so fades also work on iOS.

## Verify

Requires Node.js 22.12+ and Python 3.

```sh
npm ci
npx playwright install --only-shell chromium
npm run lint
npm run typecheck
npm test
npm run test:browser
```

The code is plain JavaScript, type-checked in strict mode by TypeScript through JSDoc annotations (`checkJs`) and linted with ESLint. The Node suite checks round rules and projection alignment. The Playwright suite plays real rounds in headless Chromium: turn order, rapid resets, keyboard navigation, touch on high-DPI screens, short and narrow viewports, reduced motion and the sound toggle. CI runs everything on each push and pull request.
