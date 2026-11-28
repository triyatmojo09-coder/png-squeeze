# PNG Squeeze

Lossless PNG re-encoder for make.fun competition
`png-squeeze-01-run-20261127`: squeeze 1280x720 RGBA screenshots into the
smallest PNG, in one 60-second run over a set of 8.

## How it works

`main.ts` (Node 22, no installs, deterministic — no clock, no randomness):

1. **Decode** each screenshot to RGBA with a small PNG decoder.
2. **Pick the smallest lossless form**: a palette (colour type 3, with `tRNS`
   when some colours are transparent) when the image holds at most 256
   colours; grey (type 0) or grey+alpha (type 4) when every pixel is grey;
   RGB (type 2) or RGBA (type 6) otherwise, with a `tRNS` key when the image
   has a single fully transparent value and everything else is opaque.
3. **Pick a filter per row**: fixed filters, the minimum-sum heuristic, the
   fewest-distinct-pairs heuristic, and brute force (each filter's row
   compressed by zlib after the 32 KiB before it). Every form x filter choice
   is screened with zlib level 9 and the smallest file wins.
4. **Re-encode the winner with an optimal-parsing DEFLATE** written for this
   entry (hash-chain match finding, forward dynamic-programming parse, first
   under fixed Huffman costs then under dynamic costs from the first pass,
   per-block dynamic Huffman tables, fixed-block fallback). A 256 KiB sample
   decides whether the optimal parse runs at all: on some data (flat palettes,
   unfiltered RGB) it loses to zlib, and the sample test skips the full run
   there. The smaller of the two streams is kept.

## Local score (practice set)

`node cli/makefun.mjs grade-local --kit . --bot . --driver process`
gives **about 715,000** (8/8 answered and passed, deterministic), against the
house baseline fixed-paeth 1.0.0 at 420,399. The reference compressor scores
about 760,000–790,000 on the same set.

## Licence

MIT (see LICENSE).
