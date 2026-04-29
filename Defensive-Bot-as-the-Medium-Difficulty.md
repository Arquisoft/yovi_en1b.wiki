### Context

The game needed a bot between the fully random `RandomBot` and the strong MCTS-based `HardBot`. We wanted a difficulty level that feels reactive to the player's moves without requiring heavy computation, so it could respond quickly and give new players a fair challenge.

### Decision

`DefensiveBot` (registered under the name `"medium"`) implements a single rule: look at the opponent's most recent placement and pick a random empty neighbor of that cell.

```rust
if let Some(Movement::Placement { coords, .. }) = history.last() {
    let neighbors = coords.neighbors(board_size);
    let empty_neighbors: Vec<_> = neighbors
        .into_iter()
        .filter(|n| game.board().is_empty_at(n))
        .collect();

    if !empty_neighbors.is_empty() {
        return empty_neighbors.choose(&mut rand::rng()).copied();
    }
}
// Fallback: random empty cell
```

If no empty neighbors exist (e.g. the opponent played into a crowded area) the bot falls back to a uniformly random move, the same behavior as `RandomBot`. No game tree search or scoring function is needed.

### Consequences

- Response time is O(neighbors) ≈ constant; there is no noticeable latency difference from `RandomBot`.
- The bot disrupts simple linear chains, which is enough to challenge players who have not yet learned to play around their opponent.
- It has no offensive strategy of its own — an experienced player can beat it consistently by playing away from their last move, so the difficulty gap to `HardBot` remains large.
- The strategy name in the registry is `"medium"` (not `"defensive_bot"`), which aligns with the difficulty labels used in the frontend and the `users` service routing.