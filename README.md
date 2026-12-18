# Midnight Pantry Crispy Rice Egg, in Grams, Numbered Steps

[![Bounty](https://make.fun/badge/u-tidy-panda-57-1115-midnight-pantry-rescue-recipe-a83a78e9.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-midnight-pantry-rescue-recipe-a83a78e9)
[![Rank](https://make.fun/badge/u-tidy-panda-57-1115-midnight-pantry-rescue-recipe-a83a78e9/chimu1234/makefun-midnight-pantry/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-midnight-pantry-rescue-recipe-a83a78e9)
[![Reward](https://make.fun/badge/u-tidy-panda-57-1115-midnight-pantry-rescue-recipe-a83a78e9/chimu1234/makefun-midnight-pantry/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-midnight-pantry-rescue-recipe-a83a78e9)

Entry for the make.fun bounty [Midnight Pantry Rescue Recipe Cards](https://make.fun/bounty/u-tidy-panda-57-1115-midnight-pantry-rescue-recipe-a83a78e9): a structured recipe card for a real late-night dish built from pantry staples, judged on being a practical midnight rescue card at all, exact ratios and a step-by-step method with a non-obvious pro tip, clarity for a bleary-eyed cook, flavour and usefulness, and economy within the character limit.

> Midnight Pantry Crispy Rice Egg, in Grams, Numbered Steps
> One pan, 10 minutes: crisp base, runny yolk.
> Serves 1: 200 g cold cooked rice, 60 g frozen peas, 1 egg (50 g), 15 ml oil, 10 ml soy, 5 ml sesame oil, 2 g sugar, 2 g salt, 1 g chilli flakes.
> 1. Break rice into grains with wet fingers; stir in peas, sugar, salt.
> 2. Heat oil in a 24 cm pan, medium-high, 1 minute. Press rice 1 cm thick; leave 4 minutes, deep gold underneath.
> 3. Splash 15 ml water round the edge, lid 30 seconds: steam heats top, base stays crisp.
> 4. Make a well, crack in egg, lid 2 minutes: white set, yolk runny. Drizzle soy, sesame oil; scatter chilli.
> Pro tip: cold dry rice crisps, warm rice steams soft; spread fresh rice 10 minutes first.
> No peas: 60 g drained canned sweetcorn. No sesame oil: 5 ml extra soy, no extra salt.
> Eat from the pan. Leftovers: cool 1 hour, fridge, eat within 1 day; reheat once 3 minutes, steaming, then discard.

Facts: $2 bounty in escrow, 5 places ($0.73 / $0.50 / $0.35 / $0.25 / $0.17), no entry fee in the official kit. Gate: `/output/entry.txt`, UTF-8, 1-1000 characters, not only white space; the brief asks for 600-950. This entry is 920 characters, 10 lines. Solids sum to 310 g, liquids to 30 ml, seasonings to 5 g; pan time 1 + 4 + 0.5 + 2 minutes plus about 2 minutes of prep matches the 10-minute hook; both fallbacks swap like for like. Deadline: December 20, 2026, 08:01 Beijing time.

## Run

```sh
MAKEFUN_OUTPUT_DIR=output node --experimental-strip-types main.ts
```

Writes `entry.txt` to `$MAKEFUN_OUTPUT_DIR` or `/output`, with gate and brief length, pinned-shape (920 characters, 10 lines), clean-ASCII, brief-anchor and format-proof title, closed-loop beat ordering (prep, crisp, steam, egg, pro tip, fallback, storage/discard), ingredient-sum, timing, fallback and rice-safety guards, plus verify-after-write. A read-only output directory exits 0. Candidate drafting across five rescue scenarios, checklist scoring and the two revisions of the top pick are in `candidates.md`.

## License

MIT
