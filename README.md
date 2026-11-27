# png-squeeze — Squeeze screenshots into the smallest PNG

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/getter-robo1/makefun-png-squeeze/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/getter-robo1/makefun-png-squeeze/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

Entry for make.fun's **Squeeze screenshots into the smallest PNG, 27 November
2026** bounty
([bounty page](https://make.fun/bounty/png-squeeze-01-run-20261127)): one
program, `main.ts`, that rewrites each 1280x720 RGBA screenshot as a
lossless PNG in as few bytes as it can.

## How it squeezes

Per image, it screens several lossless forms and keeps the smallest by a
real zlib run:

- **Colour reduction** — a palette (colour type 3 + tRNS) when the image
  holds at most 256 colours, tried in most-frequent-first, first-seen and
  luminance order; grey (type 0) or grey+alpha (type 4) when every pixel is
  grey; RGB (type 2) or RGBA (type 6) otherwise. A single fully transparent
  colour no opaque pixel uses becomes a tRNS key instead of an alpha channel.
- **Filter search** — fixed filters 0–4 per row, the minimum-signed-sum and
  fewest-distinct-byte-pairs heuristics, and brute force (every row tried
  under all five filters, each trial compressed with the 32 KiB written
  before it as dictionary).
- **Final deflate** — the three best candidates are re-compressed at zlib
  level 9 (default and filtered strategies, memLevel 8 and 9) and the
  smallest stream wins.

Only Node built-ins are used, and the program is fully deterministic: no
clock, no randomness, no environment input affects the output.

## Run

```sh
node main.ts   # reads $MAKEFUN_INPUT_DIR (default /input),
               # writes $MAKEFUN_OUTPUT_DIR/<id>/image.png (default /output)
```

## Practice-set result

Scored with the kit's own scorer on the practice set (8 instances):

| instance | theme | bytes | points (of 1000) |
|----------|-------|-------|------------------|
| i001 | flat  | 12,496  | 718.370 |
| i002 | rich  | 51,852  | 705.539 |
| i003 | alpha | 106,527 | 675.101 |
| i004 | grey  | 105,518 | 696.843 |
| i005 | flat  | 16,552  | 742.251 |
| i006 | rich  | 178,492 | 691.142 |
| i007 | alpha | 60,890  | 701.871 |
| i008 | grey  | 24,897  | 714.158 |

**Score 705,659** (house baseline fixed-paeth 1.0.0: 420,399). Every instance
exact, all 8 answered. One run of the whole set takes ~27 s on one CPU
(limit 60 s); two runs write byte-identical outputs.

## Licence

MIT — see [LICENSE](LICENSE).

---

Built for the make.fun bounty. Play more entries and earn with my referral link: https://make.fun/r/thf4xkts
