# png-squeeze-20261127

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/pasukangaming/png-squeeze-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/pasukangaming/png-squeeze-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

Squeeze screenshots into the smallest PNG — a [make.fun](https://make.fun/bounty/png-squeeze-01-run-20261127) bounty entry.

## What it does

`main.ts` is a lossless PNG re-encoder that takes stored RGBA screenshots
(1280x720) and rewrites each one as small as possible, pixel-for-pixel:

1. **Decode** the PNG itself: chunk parsing (IHDR/PLTE/tRNS/IDAT/IEND, CRC-32),
   `inflateSync`, unfiltering (filters 0–4, Paeth) into RGBA.
2. **Analyse** each image: opaque? grey? distinct colour count (capped at 257)?
   Is there a single transparent key colour?
3. **Try every candidate form** — palette (type 3, ordered by frequency or by
   luminance, transparent entries first), grey (type 0), grey+alpha (type 4),
   RGB (type 2), RGBA (type 6), and tRNS-key forms (type 0/2 + tRNS chunk
   instead of an alpha channel) — and screen each with several per-row
   filter strategies: fixed filters, minimum-absolute-sum, fewest distinct
   adjacent byte pairs, and brute force by per-row zlib cost with the
   previous 32 KiB as dictionary.
4. **Keep the smallest**: the best (form, filter) pair is screened at zlib
   level 6, then re-compressed at level 9 in three variants; the smallest
   stream wins (level 9 is occasionally larger than level 6).
5. **Write** a minimal PNG: IHDR, PLTE?, tRNS?, one IDAT, IEND. No other
   chunks. Fully deterministic — every choice is by size, in fixed order.

## Usage

```sh
node main.ts
```

Reads `$MAKEFUN_INPUT_DIR` (default `/input`) — one `image.png` per
instance directory — and writes `$MAKEFUN_OUTPUT_DIR` (default `/output`).

## Stack

Plain JavaScript in a `.ts` file (Node 22 erasable syntax only), using only
`node:zlib`, `node:fs`, and `node:path`. No dependencies.

## License

MIT — see [LICENSE](LICENSE).
