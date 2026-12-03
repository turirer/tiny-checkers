# Tiny checkers engine in 4 KB of Python

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/turirer/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/turirer/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An entry for the make.fun bounty
[The strongest checkers engine in 4 KB of Python](https://make.fun/bounty/tiny-checkers-01-run-20261201).

`main.py` (Python 3.13, standard library only, at most 4,096 bytes) is a
complete English-draughts engine: full move generation with compulsory
multi-jumps and crowning, negamax alpha-beta search with a transposition
table, killer/history move ordering and a capture quiescence search, an
incrementally maintained evaluation (material, piece-square terms and an
endgame material scale), and the 40-ply no-capture draw built into the
search. It searches to a fixed node budget, never a clock, so a replayed
trial plays the same moves. The source is packed with lzma inside the
4 KB limit.
