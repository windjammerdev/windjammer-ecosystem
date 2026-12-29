# wj-prop

## Purpose
Random-input testing of properties with reproducible seeds and shrinking.

## Inputs / outputs
- In: a `Config`, input bounds and a property closure.
- Out: a `Report` (`ok`, cases run, seed, failing case, first and shrunk counterexample).

## Layout
- `src/rng.wj` (PCG32), `src/tape.wj` (the byte tape and its draws), `src/check.wj` (runner and shrinking; every generator draws from a tape); `tests/prop_test.wj` (PCG reference vectors, shrink results), `tests/tape_test.wj` (tape draws, spans, replay).

## Invariants
- A tape is its bytes: replaying `Tape.bytes()` through `tape_replaying` decodes the same values and spans. A replay past the last byte reads 0 and sets `overran`.
- Pure: no I/O, no capabilities, no clock. The same seed gives the same cases.
- Integer arithmetic on the generator state wraps on purpose (`wrapping_mul`, `wrapping_add` on `u64`); everything else is overflow-checked.
