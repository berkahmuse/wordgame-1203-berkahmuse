# Category Countdown

[![make.fun](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/c/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/berkahmuse/wordgame-1203-berkahmuse/rank.svg)](https://make.fun/c/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/berkahmuse/wordgame-1203-berkahmuse/reward.svg)](https://make.fun/c/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

Entry for [Build a Word Game People Want to Play](https://make.fun/c/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
on make.fun.

Sixty seconds, one category, one letter: name an animal, food, city,
job, sport or instrument starting with the letter shown. Fast answers
build a combo up to x5, wrong guesses and repeats break it, and SKIP
deals a new letter for three seconds of clock. Embedded word lists
(hundreds of entries per category), keyboard and mouse, synthesized
blips, fully offline with no network requests.

## Play

```sh
node serve.ts   # http://localhost:8434
```

Type your answer and press ENTER. The how-to-play panel is in the
game itself, under the play area.

## Layout

- `game/index.html` — the whole game, word lists included
- `main.ts` — hand-in: copies `game/` + `screenshots/` out and
  writes `dossier.json` via `vendor/makefun-game.ts`
- `screenshots/` — 4 real renders (`?shot=start|play|combo|end`)
- `serve.ts` — local play-test server on port 8434

MIT licensed, see `LICENSE`.
