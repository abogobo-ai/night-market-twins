# Night Market Twins — Spot the Difference

[![make.fun competition](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/abogobo-ai/night-market-twins/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/abogobo-ai/night-market-twins/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)

Two twin stalls at an Indonesian night market, a handful of quiet lies in
the right-hand glass. **Night Market Twins** is a complete
spot-the-difference game that runs offline in a desktop browser from static
files — no build step, no network request, every lantern, cat and skewer
drawn procedurally on canvas.

![Sate Smoke mid-round: three differences ringed, two still hiding](screenshots/1-sate.jpg)

## How to play

- Compare the **left twin** and the **right twin**. Click a difference in
  either stall to ring it on both.
- The counter shows how many differences remain; the clock is the market
  closing. A wrong click costs 5 seconds and breaks your combo.
- Clean finds build a combo multiplier (up to ×5). Hints are scarce —
  three per stall, −50 points each.
- Six stalls — Sate Smoke, Kopi Corner, Toy Cart, Flower Row, Book Nook,
  Jamu & Herbs — hide 5 to 10 differences each, **45 named differences**
  in all: a lantern turned teal, a cat's tail curled the other way, a
  price board quietly rewritten, a frog that moved.
- Keyboard: arrow keys aim the reticle (it crosses between twins),
  `Enter` taps, `H` hints, `R` restarts.

## Run it

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
node serve.ts   # http://localhost:8080
```

The entry program copies `game/` and `screenshots/` to the output directory
and writes the judge dossier:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Method

One self-contained HTML file. Each stall is a seeded procedural painting
(awning, string bulbs, lanterns, goods crates, a cat on the counter, scene
props); the right twin repaints with a named difference list applied, so
every difference is a real drawn change at a recorded coordinate, never a
hidden overlay. Screenshots are real renders of the game's own canvas in
mid-round states (`?shot=<stall>&found=<n>`), several markers ringed and
several differences still unfound, counter visible.

MIT licensed. Built for the make.fun spot-the-difference competition,
16 December 2026 edition.
