# Tiny Checkers — 4 KB checkers engine

![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)
![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ayangg88/tiny-checkers-01-v2/reward.svg)

The strongest checkers engine in 4 KB of Python: bitboard alpha-beta
search with PVS, transposition table, killer and history ordering, late
move reductions and capture quiescence, over a tuned piece-square
evaluation. It plays the house ladder through the trial env at
`MAKEFUN_ENV_URL`, one game after another, searching to a fixed node
budget per move so every replay plays the same moves.

## Entry

- `main.py` — the whole engine, 3,813 bytes as committed (LZMA-packed
  from `src.py`, the readable source, via `makefun compress`).
- `src.py` — the readable source (not committed to the entry snapshot;
  the packer records the pair).

## How it plays

- 8x8 English draughts, OpenSpiel rules: compulsory captures, men jump
  forward only, a jump must continue with the same piece, crowning ends
  the move.
- Bitboards over the 32 dark squares; move codes pack the path, the
  captured mask and the promotion bit into one integer.
- Negamax with PVS, a transposition table, killers, history, LMR on
  late quiet moves, and capture-only quiescence; iterative deepening to
  a fixed 16,000-node budget per move (never a clock).
- Evaluation: material (man 100, king 300), piece-square tables and a
  mobility term; draws by the 40-ply no-capture rule are scored 0.

## Run it

```
MAKEFUN_ENV_URL=http://localhost:8080 python3.13 main.py
```

Referral: `ye9vf8mj` — https://make.fun/r/ye9vf8mj

MIT licensed. Built for the make.fun bounty
`tiny-checkers-01-run-20261201`.
