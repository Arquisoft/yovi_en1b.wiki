## Context

When playing against a bot, a full turn involves two things: saving the player's move and getting the bot's response. We needed to decide how to orchestrate this across the frontend, the `users` service, and the `gamey` Rust engine.

## Decision

We split a bot turn into two sequential HTTP calls, both initiated by the frontend:

1. `POST /games/:id/move` — saves the player's coordinates. The `users` service calls `gamey /compute` to get the new board state and check for a winner. As the fronted has the previous yen state of the game and the new coordinate selected, the logic of computing the new yen state should be in the game y logic.
2. `GET /games/:id/play` — requests the bot move. The `users` service calls `gamey /play` with the saved `yen_state` and the chosen strategy. The bot move is saved automatically.

The `users` service is the sole orchestrator. The frontend never calls `gamey` directly. Win detection happens after both calls via `autoFinishIfWinner`.

For more information: The sequence diagram 6.2 of the documentation ilustrate this idea: https://arquisoft.github.io/yovi_en1b/

## Alternatives Considered

- **Single endpoint for the full turn** — rejected because it conflates two operations and prevents the frontend from animating the player's move before the bot responds.
- **Frontend calls `gamey` directly for bot moves** — rejected because it breaks data ownership: only `users` writes to MongoDB.

## Consequences

- Game state in MongoDB is always consistent: the player's move is persisted before the bot is ever asked to respond.
- `gamey` stays stateless and independently testable.
- A full bot turn costs two HTTP round trips instead of one.
- The frontend is responsible for calling `/play` after `/move` when the game is still `IN_PROGRESS`.