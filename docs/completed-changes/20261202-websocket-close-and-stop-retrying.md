# WebSocket close and stop retrying

**Status:** done

Add to webapp an explicit WebSocket close, and a way for the server to stop the client helper retrying.

## Background

This came out of the client connection research in the Explore on All Fours (eoaf) project, which chose WebSockets via webapp's `ws` feature for its game page. That design needs each browser tab to stop its connection after 3 minutes of inactivity (no game update and no user input), show a disconnected overlay with a Reconnect button, and end the connection for good when a player has no access to a game or has been removed from it.

While looking at the `ws` feature, the research found two gaps in the client helper:

- **No explicit close.** `connect_ws` returns a `WsConnection` with no close method. A connection stops for good only when its reactive owner is cleaned up, or when the ticket request gets a 401. eoaf works around this by creating the connection inside something it can dispose of when the idle timeout fires.
- **No way for the server to stop retries.** A refused upgrade (e.g. a 403 or 404 from the app's handler) is treated like a network drop, so the helper retries forever (1–30 s backoff with jitter). eoaf works around this by accepting the upgrade and sending a terminal message (no access, removed) instead of refusing it.

The research suggested a refused upgrade or a close code as possible ways for the server to tell the helper to stop; it did not choose between them. webapp was not changed by that research, and eoaf works with today's behavior, so this is an enhancement for apps rather than a blocker.

Links:

- [`eoaf/docs/completed-research/20261201-client-connection-design.md`](../../../eoaf/docs/completed-research/20261201-client-connection-design.md): the research that found both gaps ("What was looked at" and "Identified Work").
- [`eoaf/docs/design/client-connection.md`](../../../eoaf/docs/design/client-connection.md) §3.3 and §4.3: eoaf's game WebSocket protocol (terminal messages instead of refused upgrades) and how it stops the connection for the idle timeout (the workarounds).
- [`docs/implementation-guide.md`](../implementation-guide.md) §5: webapp's `ws` feature as apps use it (ticket auth, keepalive, reconnect).
- [`crates/webapp-client/src/ws.rs`](../../crates/webapp-client/src/ws.rs): the client helper (`connect_ws`, `WsConnection`, the reconnect loop).

## Clarifications

Refused upgrade or close code? A refused upgrade can't work: browser JS never sees the HTTP status of a failed WebSocket handshake. `onclose` reports code 1006, the same as a network drop. So the server accepts the upgrade and then closes the socket with a code.

Which close codes should stop the helper?
**Decision:** any code in 4000–4999, the range WebSocket reserves for applications. Each app chooses what its codes mean (e.g. 4403 no access, 4410 removed). Every other code (1000, 1001, 1006, …) still retries.

How does an app start again after an explicit close (e.g. eoaf's Reconnect button)?
**Decision:** `WsConnection` gets `close()` and `reconnect()`. `reconnect()` restarts the same handle (fresh ticket, backoff reset), so the app keeps one handle and its status signal.

Can the app read which code stopped the connection?
**Decision:** yes, through a new `close_code: Signal<Option<u16>>` field on `WsConnection`: `Some(code)` when a server 4000–4999 close stopped it, `None` otherwise. `WsStatus` is unchanged, so Deep Space's exhaustive match keeps compiling.

## Implementation Plan

**Files to modify:**
- `crates/webapp-client/src/ws.rs`:
  - `WsConnection` gains `pub close_code: Signal<Option<u16>>`, `close()` and `reconnect()`.
  - `onclose` stops for good on codes 4000–4999 and records the code.
  - An epoch counter stops a ticket fetch or retry timer from before a `close()` from opening a socket after a `reconnect()`.
  - The start logic (ping interval, first attempt) moves into a `start` method that `connect_ws` and `reconnect()` share.
  - Doc comments updated, including on `WsStatus::Closed`.
- `example/server/src/main.rs`: the echo route closes with code 4000 when it receives the text `stop`, to demonstrate a server stop.
- `example/client/src/main.rs`: the echo demo gets Close and Reconnect buttons and shows the close code.
- `docs/implementation-guide.md` §5: `close()` / `reconnect()`, `close_code`, and the server side (close with a 4000–4999 code to stop the client, and why refusing the upgrade doesn't work). Also corrects the note that the ticket 401 is the only way to stop it.
- `CLAUDE.md`: the `connect_ws` bullet in the client conventions.
- `Cargo.toml`: workspace version 0.6.0 → 0.7.0 (new public API; same practice as the earlier changes).

**Approach:**
- Client only. The server side needs no framework code: apps send `Message::Close(Some(CloseFrame { code, reason }))` with axum.
- `close()`: drops the socket (callbacks detached, so no reconnect), clears the ping interval, sets `Closed`, and bumps the epoch. It's idempotent.
- `reconnect()`: does nothing unless the connection is stopped (closed by the app, by the server code, or by a 401). Otherwise it clears `close_code`, resets the backoff, restarts the ping interval and makes a new attempt. It works after a 401 too, so an app can retry after the user signs in again.
- Owner cleanup still stops the connection for good. After cleanup `reconnect()` does nothing (`try_with_value` on the disposed `StoredValue`).

**Risks / things to watch for:**
- `close()` called from inside `on_message` (e.g. on a terminal message) drops the `onmessage` closure while it is running. That's safe: wasm-bindgen defers freeing a closure that is being called until the call returns. The same applies to stopping from `onclose`.
- trunk's dev WebSocket proxy has to pass the server's close code through to the browser. Check under `trunk serve` as well as on the production-style `:3000` run. If trunk drops the code, document that limitation for local dev.
- eoaf's design docs (in a separate repo) describe the workarounds. They are not changed here; eoaf can adopt the new API later.

## User Feedback

The user tested the example echo demo (`trunk serve` + example server) and asked for no adjustments.
