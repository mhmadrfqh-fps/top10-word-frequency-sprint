# Fastest Top-10 Word Frequency Sprint

[![make.fun](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636.svg)](https://make.fun)
[![rank](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/mhmadrfqh-fps/top10-word-frequency-sprint/rank.svg)](https://make.fun)
[![reward](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/mhmadrfqh-fps/top10-word-frequency-sprint/reward.svg)](https://make.fun)

Entry for the [make.fun](https://make.fun) bounty
`u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636`: read the one
file in the input directory (`MAKEFUN_INPUT_DIR`, fallback `/input`), count
lowercase `a-z` words separated by whitespace, and write the 10 most frequent
words as `word count` lines to the matching `.out` file in the output
directory (`MAKEFUN_OUTPUT_DIR`, fallback `/output`), ordered by count
descending with ties broken lexicographically ascending (a prefix sorts
before its extensions, and ties at rank 10 are cut by that order). The score
is CPU time net of a do-nothing entry, so every part of the design below is
about not doing work.

## Strategy

**Packing instead of strings.** Any byte `>= 97` is a letter and anything
below it is a separator, so one pass over a `Uint8Array` view of the input
buffer tokenizes it. A word of up to 12 letters is packed into two integers
(first 6 letters, next 6), each letter a base-32 digit 1-26. The packing is
injective across lengths -- a shorter word's value sits in a lower range than
any longer word sharing its prefix -- so the pair `(lo, hi)` is the word's
exact identity. No string is allocated per token, and no hash-only shortcut
is taken: the full packed word is compared on every probe, so crafted
hash-collision pairs and the word `constructor` are handled exactly.

**A typed-array hash table instead of a Map.** Counts live in a custom
open-addressing table (`Int32Array` keys and counts, linear probing, sized
from the input length at roughly one slot per 24 input bytes, grown at 70%
load). That measured consistently faster than a `Map` keyed by strings, a
`Map` keyed by a packed number, and a single-`Float64` packed-key table
(base-27, up to 11 letters). Counts are `Int32`, far above the 131,074
maximum. Words longer than 12 letters -- rare in prose, and the only ones
that can share a 2,999-letter prefix -- fall back to a `Map` keyed by the
full string.

**A native path for very long words.** When words are thousands of letters
long, scanning byte by byte in JS is the bottleneck and the native regex
engine wins. The program samples three 16 KB slices (start, middle, end);
if the average sampled word is at least 20 letters, it counts with
`match(/[a-z]+/g)` + `Map` instead. Sampling costs well under a millisecond
on normal inputs and turns the long-word shape from the slowest case into
one of the fastest.

**Cheap startup.** `main.ts` is the one-line `import './main.mjs';` the
rules allow: Node's type-stripping transform charges per byte of `.ts` it
loads (measured locally at roughly 90 ms of wall time for a 5 KB file on
this machine, on top of a fixed `.ts` loader cost the null entry also pays),
while a plain `.mjs` loads as-is. Inside, `process.getBuiltinModule`
(available since Node 22.3; the grader runs 22.23.4) skips the ESM import
machinery for `node:fs`.

**Top-10 without sorting everything.** Selection scans the table once,
decoding a packed word back to a string only when its count can challenge
the current tenth place, and keeps a sorted list of at most 10 by
(count desc, word asc). Tie-heavy inputs (tens of thousands of words with
the same count) therefore cost one short decode-and-compare per tied word,
not a full sort.

## Benchmarks

Measured locally (Node 24, shared 1.5-CPU VM, so absolute numbers are far
above a grader's; medians of 15 interleaved runs, CPU time including Node
startup). "Reference-style" is the house approach -- read latin1, slice each
word, count in a `Map`, keep the best 10 -- and "regex split" is
`split(/[^a-z]+/)` + `Map` + full sort. All three were packaged identically
behind the same one-line `main.ts`, so the comparison is algorithm against
algorithm.

| Case | Reference-style | Regex split | This entry | vs reference |
| --- | ---: | ---: | ---: | ---: |
| Practice example (1.37 MB, 210k tokens, 20k distinct) | 265 ms | 273 ms | 208 ms | -21% |
| Prose-like (1.85 MB, 240k tokens, 20k distinct) | 276 ms | 325 ms | 221 ms | -20% |
| Few distinct (2.71 MB, 430k tokens, 7 distinct) | 253 ms | 325 ms | 211 ms | -16% |
| Many distinct (3.48 MB, 450k tokens, 85k distinct) | 384 ms | 522 ms | 241 ms | -37% |
| Tie-heavy (2.04 MB, 264k tokens, 88k distinct, most count 3) | 330 ms | 487 ms | 269 ms | -18% |
| Very long words (3.99 MB, 3,000-letter words) | 215 ms | 195 ms | 197 ms | -9% |

Variants measured and rejected along the way: `match(/[a-z]+/g)` + `Map`
(slower than split on normal text, only wins on very long words, hence the
sampling switch), a packed-number `Map`, a `Float64` packed-key table,
interleaved key/count storage, a rolling per-letter hash, two-pass
scan-then-pack, scanning a latin1 string with `charCodeAt`, and table
densities from one slot per 6 to per 48 input bytes (24 was the sweet spot;
denser tables pay in probe length and end-of-run scan, sparser ones in cache
misses and rehashing).

## Correctness

Verified byte-exact against all four public examples, plus hand-built cases:
ties at rank 10, prefix ordering (`a < aa < ab < aba < abb < b`),
`constructor` and other prototype names, 3,000-letter words sharing a
2,999-letter prefix (both through the sampling path and the small-input
fallback), a count of 131,074, mixed space/tab/CR/LF runs with leading and
trailing whitespace, no trailing newline, empty and whitespace-only input,
fewer than 10 distinct words, the 11/12/13-letter packing boundary, anagram
collision pairs, and randomized fuzzing against a reference counter across
normal, long-word, and tie-heavy shapes.

## License

MIT, see [LICENSE](LICENSE).
