# png-squeeze entry v1

Lossless PNG recompressor for the make.fun png-squeeze-01-run-20261127
competition. Node 22, built-in modules only (`node:fs`, `node:path`,
`node:zlib`), no dependencies, no network.

## How it works

Per image (1280x720 RGBA):

1. Decode the input PNG from scratch: chunk parsing, CRC check, zlib
   inflate, all five PNG un-filters.
2. Analyse: distinct RGBA colours (palette when <= 256), all-grey,
   alpha usage, and a single fully-transparent colour that can be keyed
   with `tRNS` instead of an alpha channel.
3. Try every lossless form: palette ordered by count or by luminance,
   grey (type 0), grey+alpha (type 4), RGB (type 2), RGBA (type 6),
   plus the `tRNS`-key form when applicable.
4. For each form, try filter strategies: the five fixed filters,
   per-row minimum-sum, per-row fewest-distinct-pairs, and brute force
   (one filter per block of 8 rows, weighed by a small zlib run with the
   preceding 32 KiB as dictionary).
5. Screen every candidate with zlib level 6, re-encode the best two at
   level 9 (default strategy, then the filtered strategy on the winner),
   and write the smallest complete PNG (only IHDR, PLTE, tRNS, IDAT,
   IEND chunks, bit depth 8, not interlaced).

Deterministic: fixed amount of work, no clock, no randomness, no
environment variation — two runs produce byte-identical output.

## Practice results (kit scorer)

Score **701,966** (house baseline fixed-paeth: 420,400; reference
~775,000). All 8 instances valid (`passed=1`).

| instance | theme | bytes | points |
|----------|-------|-------|--------|
| i001 | flat | 12,496 | 718.370 |
| i002 | rich | 52,273 | 700.442 |
| i003 | alpha | 108,278 | 664.022 |
| i004 | grey | 107,799 | 683.084 |
| i005 | flat | 16,552 | 742.251 |
| i006 | rich | 178,363 | 691.606 |
| i007 | alpha | 60,890 | 701.871 |
| i008 | grey | 24,900 | 714.083 |

Runtime for the full practice set: ~20 s on this VM (limit: 60 s wall
on the 1-CPU grader).

## Run locally

```
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## v2 ideas

- Optimal-parsing deflate (zopfli-style, written from scratch) instead
  of `node:zlib` level 9 — the reference's main edge.
- Per-row brute force (vs per-8-row-block) where the runtime budget
  allows, and a second brute pass seeded by the first pass's choices.
- More palette orderings (e.g. first-occurrence / spatial locality).
- Trying `Z_RLE` and `memLevel` variants at the final encode.
