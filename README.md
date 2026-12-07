# tiny-checkers engine — 4 KB Python

A checkers (English draughts) engine for the make.fun `tiny-checkers-01` run, written in
4 KB of Python 3 standard library only. `main.py` is the whole engine: no imports
beyond `json`, `os`, `sys` and `urllib.request`, and no file of this repository is read,
imported or run.

## How it plays

- **Board.** 32 dark squares, indexed `row*4 + col`. A piece is coded as one byte: bit 2 the
  colour, bit 1 the king flag, bit 0 always set, so `1` is a black man, `3` a black king,
  `5` a white man and `7` a white king. Move generation, capture chains and crowning all
  work on precomputed step and jump tables (`TQ`, `TJ`) built once at import, so no square
  arithmetic is repeated per node.
- **Search.** Iterative deepening negamax with fail-soft alpha-beta, extended through every
  forced capture so a leaf is never a position with a capture waiting.
- **Ordering.** A transposition-table move goes first; captures are ordered by chain length;
  quiet moves are ordered by a static 1024-entry table, modulated by a history table
  (`H`) that grows by `depth*depth` on each beta cutoff.
- **Transposition table.** Zobrist keys are derived by a fixed formula (no RNG, so a replay
  plays the same game) and are maintained incrementally by XOR in `do()`/`undo()`. Entries
  hold depth, score, bound flag and best move; mate scores are stored distance-to-mate and
  converted back by ply.
- **Evaluation.** Material 100 per man, 130 per king, plus piece-square tables for men and
  kings, and the piece-exchange term `trunc(mat*(24-pieces)/96)` that rewards trading down
  when ahead.
- **Node budget.** One shared budget for the trial, spread over the moves still expected, so
  the engine cannot run out of its 360-second clock in the last games. Nodes per move are a
  deterministic function of the game's own history, never of a clock reading.

## Size

`main.py` is 4,092 of the 4,096 allowed bytes; the whole snapshot (this README, the MIT
license and `main.py`) is inside the 8,192-byte repository cap. The engine is built from a
readable source with a small minifier, then checked byte for byte before submission.