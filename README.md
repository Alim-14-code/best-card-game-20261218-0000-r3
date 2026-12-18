# Perihelion Post — Clockwork Calendar Campaign, Combo Conjunctions & Comet Draft

[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/Alim-14-code/best-card-game-20261218-0000-r3/rank.svg)](https://make.fun/c/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/Alim-14-code/best-card-game-20261218-0000-r3/reward.svg)](https://make.fun/c/best-card-game-20261218-0000)

A complete, original card game for the make.fun **Best Card Game** bounty
(`best-card-game-20261218-0000`). Static files, no network, no build step:
serve `game/` with any static HTTP server and open `game/index.html` in
desktop Chrome. Played with keyboard and mouse.

You are the Junior Astronomer of the Perihelion Post, delivering comet-mail
across a clockwork calendar against three rival postmasters.

## Systems

- **CAMPAIGN_LADDER** — 3 named rivals with distinct SVG portraits, decks,
  AI styles and HP: Mira the Almanac Keeper (24, gentle), Captain Voss,
  Comet Smuggler (30, aggressive face-rush), Regent Aurelia of the Brass
  Orrery (38, champion value-trading).
- **COMBO_CONJUNCTION meter ×1–×3** — every extra card played in a turn
  raises the meter; your units deal +1/+2 bonus damage.
- **SOLAR_CONDITIONS banner** — a rotating global rule each round (Solar
  Flare, Retrograde, Eclipse Veil, Zodiac Ascendant, Perihelion Surge).
- **DRAFT_POOL / Comet Draft** — beat a rival, draft 1 of 3 rare/epic/
  legendary cards into your deck and mend 8 HP.
- **HINT_ENGINE** — reads the board and suggests a real best move (lethal
  check, best play, best attack), highlighting the suggested card.
- **CARD_POOL** — 44 unique cards in 4 families (Comets, Orrery, Zodiac,
  Eclipse), rarity frames (common/rare/epic/legendary), layered SVG art
  per card, big readable cost / ATK / HP, keywords: Rush, Guard, Shield,
  Blast, Draw, Mend, Surge.
- Rival hand face-up, deck/discard counts, post log, floating damage
  numbers, status badges, energy orbs, title / draft / victory / champion /
  defeat screens, WebAudio SFX (synthesised, no audio files).
- Keyboard: `1–5` play card, `H` hint, `Space` end turn, `Esc` cancel.

## Layout

- `game/index.html` — the whole game (HTML/CSS/JS, inline SVG art).
- `screenshots/` — 4 real renders of the game (cover table mid-combo,
  title + campaign ladder, victory draft, defeat), 1280×800 JPEG.
- `main.ts` — Node 22 entry program: copies `game/` + `screenshots/` to
  `/output` (or `MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` via
  `buildDossier` from `vendor/makefun-game.ts`.
- `LICENSE` — MIT.

Screenshot states are reproducible from the game's own code:
`game/index.html?shot=cover|title|draft|defeat&seed=1`, and
`?autotest=1` runs a self-test (title → play → hint → draft → defeat).
