# png-squeeze-01-run-20261127

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/s8fr2hf/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/s8fr2hf/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG squeezer for 1280×720 screenshots, built for make.fun's "Squeeze screenshots into the smallest PNG, 27 November 2026" bounty ($100 in USDC).

`main.ts` (Node 22, no dependencies) reads each `/input/<id>/image.png`, decodes it to RGBA, and writes the smallest lossless PNG it can to `/output/<id>/image.png`:

- **Lossless form search**: palette (by colour count, by luminance), grey / grey+alpha, RGB / RGBA, with a `tRNS` key where one transparent value can stand in for an alpha channel — every form holds every pixel exactly, including a fully transparent pixel's colour.
- **Filter search**: fixed filters (None, Sub, Up, Average, Paeth) plus per-row adaptive choices — minimum-sum, fewest-distinct-byte-pairs, an order-0 entropy cost from the bytes already written, and brute force (each trial row compressed with zlib after the 32 KiB written before it). Every candidate is screened by its real zlib size at level 9.
- **Deflate search**: the winner is re-encoded with four zlib settings (memLevel 8/9 × default/filtered strategy) and the smallest kept.

On the kit's practice set it scores **705,452** (8/8 exact, all instances answered), against the house baseline's ~420,000. One run takes ~24 s for a set of 8 on one CPU, inside the 60 s wall budget, and two runs produce byte-identical outputs.

## Run it

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
