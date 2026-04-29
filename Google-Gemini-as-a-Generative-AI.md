### Context

We wanted to explore whether a large language model could play Y at a reasonable level without any hand-coded game tree logic. The Gemini API was available, and integrating it as an optional fourth bot would let us test LLM-based game play as a proof of concept. The main technical constraints were: (1) `YBot::choose_move` is a synchronous trait method called from inside an async Axum handler, and (2) the API key must never be hard-coded in source or logged.

### Decision

`GenerativeAIBot` is constructed only when `GEMINI_API_KEY` is present in the environment (`from_env()` returns `None` otherwise), so the server starts without errors even without the key.

```rust
pub fn from_env() -> Option<Self> {
    std::env::var("GEMINI_API_KEY")
        .ok()
        .filter(|k| !k.trim().is_empty())
        .map(|api_key| Self { api_key, api_url: GEMINI_API_URL.to_string() })
}
```

To avoid blocking the Tokio async runtime with a synchronous HTTP call (`reqwest::blocking`), the request is made inside a plain OS thread spawned ad-hoc, and the result is returned via a `std::sync::mpsc::sync_channel`:

```rust
let (tx, rx) = mpsc::sync_channel(1);
std::thread::spawn(move || {
    let result = do_http_request(&api_key, &prompt, &api_url);
    let _ = tx.send(result);
});
rx.recv_timeout(Duration::from_secs(20))
```

The prompt sent to Gemini includes: a natural-language description of Y's rules, the full board in a visual triangle layout with barycentric coordinates, the list of legal moves, and explicit instructions for bomb cells when the Explosions variant is active. Gemini is instructed to reply with only `x=N,y=N,z=N`.

If the API call fails, times out, or returns coordinates that are not a legal move, `choose_move` falls back silently to a random legal move so the game never crashes.

### Consequences

- The bot is entirely optional: removing `GEMINI_API_KEY` from the environment simply removes `"gemini"` from the registry without affecting any other bot or endpoint.
- Response time is dominated by the Gemini API round-trip (~1–5 s); the OS thread approach keeps the async executor free for other requests during that wait.
- Move quality depends on the prompt and the model version. The current prompt instructs Gemini to check for immediate wins and blocks first, which covers the most critical cases. Complex positional play is unreliable.
- When the Explosions variant is active, the prompt includes detailed bomb rules and annotates bomb cells in the legal-moves list with `[BOMB — triggers explosion]`, so the model does not need to infer explosion mechanics itself.
- The `api_url` is injectable at construction time (via `with_url_override` in tests) so unit tests can point to `http://127.0.0.1:1` and get an immediate connection-refused error without any network dependency or timeout.
