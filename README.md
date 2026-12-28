# Catur 3D — Living Chess

An animated 3D chess game for phone and desktop, built with
[Three.js](https://threejs.org/) and AI assistance. Every piece is alive:
it breathes, hovers, leaps to its square, topples when captured, and the
king shakes with a red glow in check.

▶ **Play in your browser (phone friendly):**
https://raw.githack.com/rinorasecurity/catur-3d/main/game/index.html

![Menu](screenshots/01-menu.jpg)

![Animals in the forest](screenshots/03-animals-forest.jpg)

![Warriors in the desert](screenshots/04-warriors-desert.jpg)

![Neon robots in the city](screenshots/05-robot-city.jpg)

## Features

- **4 piece skins:** Classic, Warriors, Animals, and original Neon Robots —
  switchable mid-game without resetting the position
- **5 boards/environments:** Classic palace, Desert, Forest, City, and an
  original Sky Palace — freely mixable with any skin
- **Modes:** Human vs Human on one device, Human vs Computer, Online vs
  Friend with a 6-character invite code (peer-to-peer, no account), and
  tournament matches via personal links from the private Rinora Chess
  Tournament app — the first player is host/White, the second guest/Black,
  and both devices report the finished result back to the admin's bracket
  (the bracket only advances when both reports agree; a copyable result
  code is the offline fallback). Admins/spectators can watch a match
  live via a spectator link (`role=spectator`): the host streams the
  position snapshot and every new move in real time, spectators are
  view-only (no moves, resign/draw, undo, rematch, or chat; max 20),
  and both players see a live "👁 N penonton" indicator. A spectator
  link for a regular online room can be copied from the invite box
  ("👁 Salin Link Tonton")
- **Computer levels 1–10:** level 1 blunders often, level 10 searches
  deepest (custom alpha-beta engine with quiescence search, running in a
  Web Worker so the UI never freezes)
- **Complete rules:** legal moves, check, checkmate, stalemate, castling,
  en passant, promotion with piece choice, undo, move history in Indonesian
  notation, captured pieces and material difference
- Touch, mouse, and drag-to-orbit camera; procedural sound with mute;
  adaptive quality so it stays smooth on phones

## Run locally

The game is a single self-contained file at [`game/index.html`](game/index.html).
It loads Three.js from a CDN, so it needs an internet connection on first load.

## License

[MIT](LICENSE)
