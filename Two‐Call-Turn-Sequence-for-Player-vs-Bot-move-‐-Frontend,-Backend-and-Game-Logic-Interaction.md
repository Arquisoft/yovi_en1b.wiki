# Two-Call Turn Sequence for Player vs Bot Games

**Status:** Accepted

## Context

When playing against a bot, a full turn involves two things: saving the player's move and getting the bot's response. We needed to decide how to orchestrate this across the frontend, the `users` service, and the `gamey` Rust engine.

## Decision

We split a bot turn into two sequential HTTP calls initiated by the frontend:

1. `POST /games/:id/move` -> the frontend sends the player's coordinates. The `users` service calls `gamey /compute` to get the updated board state (as the backend have the previous yen state of the game and the new coordinate selected, the logic of computing the new yen state should be in the game y logic, this is in fact another arquitectural decision itself) and check for a winner, then persists the move to MongoDB.
2. `GET /games/:id/play` -> the frontend requests the bot response. The `users` service reads the saved `yen_state`, calls `gamey /play` with the chosen strategy, and saves the bot move automatically.

The `users` service is the sole orchestrator between the frontend and `gamey`. The frontend never calls `gamey` directly.

For more information: The sequence diagram 6.3 of the documentation ilustrate this idea: https://arquisoft.github.io/yovi_en1b/

## Consequences

- Game state in MongoDB is always consistent: the player's move is persisted before the bot is ever asked to respond.
- `gamey` remains stateless and independently testable.
- A full bot turn costs two HTTP round trips instead of one.
- The frontend is responsible for calling `/play` after `/move` when the game is still `IN_PROGRESS`.