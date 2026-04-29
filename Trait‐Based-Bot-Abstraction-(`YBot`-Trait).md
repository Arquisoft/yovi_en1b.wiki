### Context

The `gamey` engine needs to support multiple bot strategies (random, defensive, MCTS, generative AI) that can be selected at runtime — either from the CLI, from the HTTP API, or from test code. We needed a common interface that allows each strategy to be implemented independently while being stored and called through a unified mechanism.

### Decision

We defined a `YBot` trait with two required methods:

```rust
pub trait YBot: Send + Sync {
    fn name(&self) -> &str;
    fn choose_move(&self, board: &GameY) -> Option<Coordinates>;
}
```

Bots are stored and shared as `Arc<dyn YBot>`, enabling cheap cloning across threads without duplicating the underlying implementation. The `Send + Sync` bounds are required because the Axum server handles bots across async tasks and threads.

### Consequences

- Each bot is an independent struct; adding a new strategy requires only implementing the trait — no changes to the server, registry, or CLI code.
- `Arc<dyn YBot>` introduces a small runtime dispatch cost (vtable lookup), which is negligible relative to the cost of any bot's `choose_move` computation.
- `Send + Sync` requirements must be upheld by every bot implementation; blocking I/O inside `choose_move` (e.g. `GenerativeAIBot`) is safe because the caller uses `tokio::task::spawn_blocking`.
