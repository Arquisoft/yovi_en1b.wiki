### Context

We needed a strong bot that could play the Game of Y competitively without requiring a large precomputed opening book or a database. Minimax with alpha-beta pruning is difficult to apply to Y because the branching factor is very high and there is no incremental evaluation function with known good heuristics for this game.

### Decision

`HardBot` uses **Monte Carlo Tree Search (MCTS)** with the **UCB1** (Upper Confidence Bound) selection formula. The algorithm runs a configurable number of simulations (default 800) from each candidate cell and selects the move with the highest win rate:

```
UCB1 = wins/visits + C * sqrt(ln(parent_visits) / visits)
```

where `C = 1.414` (√2). Each simulation plays out a full random game from the candidate position and records whether the bot's player won.

CPU-intensive computation is offloaded from the Tokio async runtime via `tokio::task::spawn_blocking` so concurrent API requests are not blocked.

### Consequences

- MCTS produces strong play without hand-crafted evaluation functions; quality scales with simulation count.
- `with_simulations(n)` allows tuning the strength/latency trade-off in tests and benchmarks.
- Running 800 simulations per move takes tens to hundreds of milliseconds depending on board size; this is acceptable for the bot API use case but would need reduction for real-time applications.
- `spawn_blocking` ensures the async executor is not starved during computation.
