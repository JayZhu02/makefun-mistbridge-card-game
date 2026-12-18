[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/JayZhu02/makefun-mistbridge-card-game/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/JayZhu02/makefun-mistbridge-card-game/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

Entry for the make.fun bounty: https://make.fun/bounty/best-card-game-20261218-0000

# Mistbridge — Duel of the Nine Bridges

An original card duel on the rain-slick canals of a bridge city. Nine stone bridges,
three rival keepers, four suits — Jade (shelter & mending), Vermilion (fire & fury),
Indigo (rain & cunning) and Gold (bells & Qi) — 36 unique illustrated cards.

## Play

Open `game/index.html` in a desktop browser. No build step, no network, no dependencies.
Pick a rival on the title screen, then:

- Each turn your Qi refills and grows by one (to 8). Click a hand card twice to summon it
  (at most four keepers per shore). Keepers wake next turn unless they have **Swift**.
- Click a glowing keeper, then an enemy keeper or the rival themself to strike.
  **GUARD** keepers must be attacked first; **Shield** absorbs damage before heart-light.
- Same-suit keepers standing together gain **+1 ⚔ Harmony** each.
- Reduce the rival to 0 ♥ to cross their bridge. Empty deck = rising rain damage.

Keyboard: `1`–`8` pick a card, `Enter` end turn, `Esc` cancel. Sound is synthesized
in-browser (WebAudio); toggle it with the ♪ button.

## Layout

- `game/index.html` — the whole game (procedural ink-wash card art, animated rain,
  canal skyline, rival AI with three difficulties).
- `main.ts` — Node 22 entry point: copies `game/` + `screenshots/` to the output
  directory and writes `dossier.json` via the vendored make.fun library.
- `vendor/makefun-game.ts` — make.fun kit library, copied unchanged.
- `screenshots/` — title, mid-duel, victory and defeat, rendered by the game itself
  (`?shot=title|play|win|lose&seed=7`, see `shots.json`).

Self-test: open `game/index.html?autotest=1` — a greedy bot plays a full duel and
reports the result in the page title.

## License

MIT — see `LICENSE`.
