### Context

The team wanted to add optional rule modifications to increase replayability. "Explosions" (bomb mode) was proposed as a variant where a random bomb cell appears on the board at the start; capturing it clears all occupied neighboring cells. We needed a design that kept the base `GameY` logic clean, integrated cleanly with YEN serialization, and worked with all existing bots.

### Decision

`GameVariant::Explosions` is one arm of the `GameVariant` enum. It is activated by calling `GameY::new_with_variants(size, vec![GameVariant::Explosions])`, which requires `size >= 7` (a minimum enforced inside the constructor to give the bomb room to detonate meaningfully).

When a player places on a bomb cell, the game engine: keeps the player's piece on the bomb cell, removes all occupied neighbors (both players' pieces), consumes the bomb, and passes the turn to the opponent immediately — even if DoubleTurn is also active. Chain detonation applies if a neighbor of the exploding bomb is itself a bomb.

Bombs are placed at game start so that no two bombs are adjacent, preventing unintended chain reactions from the initial placement.

The `GenerativeAIBot` prompt explicitly describes explosion mechanics and annotates bomb cells in the legal-moves list when this variant is active. `DefensiveBot` and `HardBot` are unaware of the variant; they treat bomb cells as ordinary empty cells and do not exploit or avoid them intentionally.

### Consequences

- The base `GameY::new()` path is completely unaffected; all variant logic is behind `self.variants.contains(&GameVariant::Explosions)` checks.
- YEN round-trips correctly: bomb positions survive serialize → deserialize → serialize without loss, which is required because the `users` service persists YEN to MongoDB between moves.
- The minimum board size of 7×7 is enforced at construction time, not in the HTTP handler, keeping the API layer free of variant-specific validation.
- Existing bots (`random`, `medium`, `hard`) continue to work in Explosions games without modification; only `GenerativeAIBot` has explicit bomb awareness in its prompt.
- Adding a new variant requires a new enum arm, a `from_name` branch, variant-specific logic inside the game loop, and optionally an additional YEN field — the HTTP router, registry, and CLI are unchanged.
