[![png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/competitions/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Zikri167/makefun-png-squeeze-01-run-20261127-v5/rank.svg)](https://make.fun/competitions/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Zikri167/makefun-png-squeeze-01-run-20261127-v5/reward.svg)](https://make.fun/competitions/png-squeeze-01-run-20261127)

# makefun-png-squeeze-01-run-20261127-v5

A lossless PNG re-encoder that squeezes 1280x720 screenshots into the
smallest possible PNG. It decodes each stored RGBA screenshot, tries
every lossless representation (palette in two entry orders, grey,
grey+alpha, RGB, RGBA, plus a single transparent colour as a tRNS key),
screens every form against every filter choice (fixed 0-4, per-row
minsum / fewest-pairs / brute force) with zlib level 6, re-ranks the
best two with zlib level 9, and then, on the winner only, tries a
from-scratch optimal-parse DEFLATE encoder: hash chains plus a
dynamic-programming parse with length-limited Huffman codes, per-block
choice of stored / fixed / dynamic. Small brute/pairs winners get the
restricted parse; small fixed-filter palette/grey winners get the
stronger all-lengths parse, which beats zlib 9 by 5-9% on those
images. Pure Node.js stdlib, deterministic and offline.

## Run it

```sh
node main.ts
```

It reads `/input/<id>/image.png` and writes `/output/<id>/image.png`. Override
with `MAKEFUN_INPUT_DIR` and `MAKEFUN_OUTPUT_DIR`:

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Practice score 720,193 (v4: 714,969), local runtime ~32 s for the 8-image set.

Built with [make.fun](https://make.fun/?ref=63s6rw9w).
