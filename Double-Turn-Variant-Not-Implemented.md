### Context

The DoubleTurn variant was implemented in the `gamey` Rust engine and is fully functional at the backend level: the engine enforces two placements per turn and the YEN format carries the `"DoubleTurn"` variant field correctly. When the time came to expose this variant in the frontend alongside Explosions, the team evaluated whether it was worth building the UI flow for it.

### Decision

We decided not to implement DoubleTurn on the frontend. The decision was not driven by technical difficulty but by two more fundamental concerns.

**The variant does not add meaningful game enjoyment.** Y is a game about gradually building a connected path across three sides of a triangle. Its strategic depth comes from the tension between advancing your own chain and disrupting the opponent's. Playing two moves per turn does not change this tension — it simply accelerates the game's pace. Both players gain the same advantage, so the relative balance is preserved but the game ends faster and with less room for recovery after a mistake. Rather than creating new strategic decisions, DoubleTurn compresses the existing ones, which makes each individual move feel less consequential. The enjoyment of Y comes from the slow, deliberate accumulation of position; DoubleTurn works against that feeling.

**The variant conflicts with Y's underlying logic.** The Game of Y is, at its core, a single-connection game — each turn is one atomic decision about where to extend or block a chain. The rule that one piece connects to its neighbors and that the first complete three-sided connection wins is elegant precisely because each placement carries full weight. Giving a player two placements per turn breaks the symmetry between "a move" and "a strategic intention": a player can place one piece to open a threat and a second piece to seal it in the same turn, collapsing what would naturally be two separate decision points into one. This is not a rule that stretches the game's possibilities; it is a rule that shortens the meaningful space between turns and, in doing so, undermines the purity of the connection game format that makes Y interesting.

### Consequences

- The `gamey` engine retains full DoubleTurn support; it remains available via the bot server API and the CLI for testing or future reconsideration.
- No frontend UI, route guard, or game-mode selector code was written for DoubleTurn, keeping the frontend simpler and the user-facing game modes unambiguous.
- If the team revisits this decision in the future, the backend work is already done and only a frontend implementation would be needed.
