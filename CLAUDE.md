# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**webapp** is a reusable framework for Rust web apps that run as a **plain website** and, optionally (the `discord-activity` Cargo feature), as a **Discord activity**, with authentication handled for both:

- **Website mode:** passwordless email (magic-link) login, plus "Sign in with Discord" and "Sign in with Google" (OAuth2 / OpenID Connect redirects) when their credentials are configured, with the session in an HttpOnly cookie.
- **Discord activity mode:** Discord Embedded App SDK `authorize` → server-side code exchange, with the session token held in WASM memory and sent as `Authorization: Bearer`.

Apps consume the library crates as git dependencies pinned to a tag, and follow the shape of `example/`. The repo is public at `https://github.com/blbergwall/webapp` (see **Releasing**).

The original "why" behind the architecture is `docs/completed-research/20261009-web-app-framework.md`. Later decisions are recorded in `docs/completed-research/` and `docs/completed-changes/`.

## Apps Built on the Framework

Two apps run on the framework in production, and a third is in development. Each pins a release tag and develops against this repo through a git-ignored `.cargo/config.toml` patch (implementation guide §1):

- **Neverending Contrivance** (`C:\Data\Dropbox\dev\rust\neverending-contrivance`): website only (no optional features); uses `session_cache` and `account::find_by_email`.
- **Deep Space** (`C:\Data\Dropbox\dev\rust\ds`): a game with the `ws` and `discord-activity` features, running on a single machine with its world in memory.
- **Fractal Gaming** (`C:\Data\Dropbox\dev\rust\fractal-gaming`, not yet deployed): website only (no optional features); uses `session_cache` and `account::find_or_create_by_email` (its admin screen grants access to emails that haven't signed in yet).

They are the framework's real consumers: check them when changing the public API, conventions or deploy templates, and look there for prior art on app-level concerns.

## Development Process

All code changes must follow the structured development process. Use the `/change` skill to start any change. Don't make code changes without an active tracking file in `docs/active-change/` at step `planned` or later. Use the `/research` skill for open questions that need investigation before a change is planned.

## Design Principles

- **Minimize dependencies.** Prefer a few lines of code over a crate (e.g. cookies are parsed and built by hand, with no `axum-extra`). When a crate is needed, choose the most minimal, widely trusted option. See the dependency table in the research doc for what was considered and rejected.
- **Minimize abstractions.** Don't add layers, traits, or generics beyond what the current feature needs.
- **All client-side code is Rust + WASM** (Leptos). The only JS is the vendored Discord Embedded App SDK and its small bridge.

## Tech Stack

| Layer | Choice |
|---|---|
| Server framework | `axum` 0.8 + `tokio` |
| Outbound HTTP | `reqwest` (rustls, json): Upstash, Resend, Discord |
| Storage | Upstash Redis over its REST API |
| Email | Resend REST API |
| Client | Leptos 0.8 (`csr`), built with `trunk` |
| Serialization | `serde` / `serde_json` |
| Hosting | Fly.io: one server serves the trunk `dist/` and `/api/*` from a single origin |

## Crate Layout

```
crates/
  webapp-common/   shared API types (serde only; must stay WASM-compatible)
  webapp-server/   library: axum auth router, Auth extractor, Upstash REST, Resend, Discord exchange
  webapp-client/   library (wasm32): mode detection, Discord SDK bridge, auth API calls, <AuthGate>
example/
  server/          bin: merges the webapp-server routes, adds app routes, serves dist/
  client/          Leptos app built with trunk
```

`default-members` excludes `webapp-client` and `example-client` (wasm32-only), so `cargo build` / `cargo test` at the root build only the host crates.

## Build & Run

```sh
# Build/test host crates (workspace root)
cargo build
cargo test

# Type-check a client crate
cargo check -p example-client --target wasm32-unknown-unknown

# The optional `ws` and `discord-activity` features: check and test the library
# crates in all four combinations (none, ws, discord-activity, both)
cargo test -p webapp-server
cargo test -p webapp-server --features ws
cargo test -p webapp-server --features discord-activity
cargo test -p webapp-server --features ws,discord-activity
cargo check -p webapp-client --target wasm32-unknown-unknown
cargo check -p webapp-client --target wasm32-unknown-unknown --features ws
cargo check -p webapp-client --target wasm32-unknown-unknown --features discord-activity
cargo check -p webapp-client --target wasm32-unknown-unknown --features ws,discord-activity

# Run the example server (workspace root); binds BIND_ADDR, default 127.0.0.1:3000
cargo run -p example-server

# Run the example client dev server (from example/client); serves :8080 and proxies /api and /health to :3000
trunk serve

# Production client build (from example/client), outputs <repo>/build/dist/
trunk build --release
```

Prerequisites: `rustup target add wasm32-unknown-unknown` and `cargo install trunk`.

**Configuration:** copy `.env.example` to `.env` (gitignored) at the repo root and fill it in. The example server loads it with `dotenvy`; the framework itself only reads environment variables (`webapp_server::Config::from_env`). Local dev uses its own Upstash database, separate from other projects.

**Live Redis tests:** `cargo test -p webapp-server --features ws,discord-activity -- --ignored` runs the tests in `crates/webapp-server/src/live_tests.rs` against the Upstash DB in `.env`. Each test uses a random key prefix (`webapp-test:<hex>:`) and, through the `live` helper, deletes exactly the keys it wrote, even when it fails: it lists them in `Written` (identity keys bring their account record along), and nothing scans the database (`KEYS`/`SCAN` walk every key, whatever the pattern). To check by hand that nothing is left, run one `SCAN` for `webapp-test:*` against the Upstash REST API after a run. Plain `cargo test` skips them.

**Local dev runs two processes. Open `http://localhost:8080`:**
- `cargo run -p example-server` runs the backend (axum, native Rust) on `:3000`: `/health` and `/api/*`. Restart it after server code changes.
- `trunk serve` runs the frontend dev server on `:8080`. It compiles the client to WASM, serves the page, rebuilds when client code changes (refresh the browser yourself, since auto-reload is disabled for Discord), and proxies `/api` and `/health` to `:3000`, so the browser sees one origin.

**Production runs only the server.** `trunk build --release` produces `build/dist/` once, and the axum server serves both the client (`STATIC_DIR`, default `build/dist`, via `tower-http` `ServeDir` as the fallback route) and `/api/*`. To check this locally, run `trunk build --release`, then `cargo run -p example-server`, and open `http://localhost:3000`.

**Dropbox:** this repo lives in Dropbox, which locks freshly built files and makes trunk fail intermittently (`os error 32/5`). So trunk outputs to `<repo>/build/dist` (gitignored), and `build/` is marked Dropbox-ignored. That's a per-machine flag; set it once after cloning (it persists because nothing deletes `build/` itself):
`New-Item -ItemType Directory -Force build | Out-Null; Set-Content -Path build -Stream com.dropbox.ignored -Value 1` (PowerShell, at the repo root). Cargo's target dir is `CARGO_TARGET_DIR`, outside Dropbox on this machine. If `os error 32` locks still occur with `build/` ignored, Windows Defender's real-time scanning of new `.js`/`.wasm` files is the likely cause: run `Add-MpPreference -ExclusionPath "<repo>\build"` in an admin PowerShell. To recover from a failed build, stop trunk, delete `build/dist`, and rerun.

**Discord app setup** (once per app, in the Developer Portal): under **OAuth2 → Redirects** add `{PUBLIC_BASE_URL}/` for each environment the website runs in (`http://localhost:8080/` for local dev, the production root), which Discord web sign-in redirects back to. For a Discord activity also: enable Activities and set the Activity URL Mapping Root `/` → the tunnel or production hostname (no `https://`). The activity's `authorize` needs *some* registered redirect URI even though the Embedded App SDK never uses it (without one it fails with `invalid_request: Missing "redirect_uri"`); the web redirects satisfy that, or use the placeholder `https://127.0.0.1`. Copy the Client ID and Secret into `.env`.

**Google setup** (once per app, Google Cloud Console → Google Auth Platform; full steps in `docs/deploy.md`): a project; Branding; Audience **External** (Testing: only listed test users can sign in, so add yourself; **Publish app** when live, no review for these non-sensitive scopes); Data Access `openid`, `userinfo.email`, `userinfo.profile`; a **Web application** client with **Authorized redirect URIs** `{PUBLIC_BASE_URL}/` per environment (exact, no spaces). The client secret is shown **only once**, at creation; copy it and the Client ID into `.env` as `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET`. Redirect changes can take minutes to hours to apply.

**Discord activity dev loop** (Discord app "webapp example", Root Mapping `/` → `webapp-dev.fadetovoid.win`):
1. Run `cargo run -p example-server` and `trunk serve` (as above).
2. Run `cloudflared tunnel run --url http://localhost:8080 webapp-dev`. It's a named tunnel, so the hostname is fixed and the URL mapping never changes. It stays in the foreground; Ctrl+C stops it.
3. Launch the activity in Discord (it's visible to the app's owner and testers).
4. Optional: to open dev tools in Discord desktop (Ctrl+Shift+I), add `"DANGEROUS_ENABLE_DEVTOOLS_ONLY_ENABLE_IF_YOU_KNOW_WHAT_YOURE_DOING": true` to `%APPDATA%\Discord\settings.json`.

In production, the URL mapping points at the deployed server.

Sanity check after a build: `GET /health` returns `ok`; `GET /api/auth/config` returns JSON; `GET /api/auth/me`, `GET /api/hello` and `POST /api/auth/ws-ticket` return 401 without a session. The signed-in example page shows a WebSocket echo demo that should report "Connected".

## Implementation Guide

`docs/implementation-guide.md` is the document **applications** read: how to add the framework, wire the server and client, the Redis key ownership rules, and the conventions apps must follow. Keep it in sync whenever the public API, conventions, or framework record prefixes change.

## Deployment

**Never deploy unless the user explicitly asks for a deploy in that moment.** Do not run `fly deploy`, `fly scale`, `fly secrets` or any other command that changes the Fly app as part of a change, a plan, or a fix, even when production would otherwise be out of date. Say that a deploy is needed, and let the user decide. Approval for one deploy doesn't carry over to later ones.

The example app was deployed to Fly.io as `webapp-example` (`https://webapp-example.fly.dev`) and has been removed (`fly apps destroy`, see `docs/deploy.md`); the files and steps remain for redeploying it. It used the repo-root `Dockerfile` (trunk + server, multi-stage), `.dockerignore` and `fly.toml`, which are also the templates apps copy, so keep them current. The `Dockerfile` pins trunk (`TRUNK_VERSION` / `TRUNK_SHA256`) to the **musl** download, because the gnu build needs a newer glibc than the bookworm builder has; keep it in step with the local `trunk --version` (bump steps under **Tool versions** in `docs/deploy.md`). Deploy with `fly deploy --ha=false` from the repo root. It ran one `shared-cpu-1x` / 256 MB machine (the smallest size) that auto-stops when idle. The deploy builds on Fly's remote builder, so Docker isn't needed locally. Secrets come from `.env` via `fly secrets import`; only non-secret settings live in `fly.toml`. Production shares the dev Upstash DB (no key prefix). Full steps, Discord portal setup, env var reference and how to adapt this for a new app: `docs/deploy.md`.

## Releasing

The repo is public on GitHub: `https://github.com/blbergwall/webapp`, default branch `main`, remote `origin` over **HTTPS**. The ssh bundled with this machine's git is broken (missing `msys-gssapi-3.dll`). Pushes authenticate with a fine-grained personal access token stored by the `wincred` credential helper. A push that prompts for credentials must run in the user's own terminal. Commits use the GitHub noreply address (repo-local `user.email = 727986+blbergwall@users.noreply.github.com`), so no personal email is published.

**Pushing is outward-facing: only push or tag when the user asks.** Apps pin a release tag (`webapp-server = { git = "https://github.com/blbergwall/webapp", tag = "vX.Y.Z" }`), so a release is:
1. Commit the changes, and bump `version` in the root `[workspace.package]` to match the new tag.
2. `git tag -a vX.Y.Z -m "vX.Y.Z"`, then `git push origin main vX.Y.Z`.
3. In each app: change `tag` and run `cargo update -p webapp-server -p webapp-client`.

**Tags are immutable once pushed:** never move or delete one (Cargo and apps' lock files expect a tag to keep pointing at the same commit). A fix is a new patch version. The repo is licensed `MIT OR Apache-2.0`. The vendored Discord SDK's license texts are in `crates/webapp-client/js/THIRD-PARTY-NOTICES`.

## Framework API Conventions (`webapp-server`)

- Apps hold a `WebApp` (config + Redis client, cheap to clone) in their axum state and `merge(webapp_server::auth_router())`. Both the router and the `Auth` extractor work for any state `S` where `WebApp: FromRef<S>`.
- `Auth(account)` on a handler means a session is required. With `discord-activity`, the bearer header wins over the cookie, and an invalid bearer is a 401 with no cookie fallback. Without it, the `Authorization` header is ignored and only the cookie counts.
- **Session TTLs (sliding; the `GETEX` read also refreshes, in one command):** website (cookie) sessions last 90 days; activity sessions (`SessionKind::Activity`) last 24 hours. Activity tokens are prefixed `dc_`, which selects the TTL without an extra lookup. Every activity launch signs in afresh and its in-memory token dies with the activity, so the short TTL clears abandoned sessions.
- **Session cache (`Config::session_cache`, runtime, off by default, no env var; single-instance apps only):** `auth::resolve_account` answers `Auth` from an in-memory `token → Account` map (`session_cache.rs`). A hit resets the Redis TTL with `EXPIRE` only once its refresh interval has passed (`session::cache_refresh_interval`: 1 day, or 1 hour for `dc_` tokens; it must stay well under the TTL), and drops the entry (401) if the key is gone. Entries idle 1 hour are swept inline, at most every 10 minutes (no background task). Logout deletes in Redis **then** removes the entry; every framework write to an `FA` record must call `update_account` after the write (today only Google linking in `account::find_or_create_by_google`). A generation counter stops a miss that read Redis before an invalidation from caching stale data.
- `account::find_by_email(redis, email)` is the public email → `Account` lookup for apps (normalizes like email sign-in; `Ok(None)` for unknown or invalid addresses), since apps must not read `F*` keys. `account::find_or_create_by_email(redis, email)` also creates the account when there's none (`Ok(None)` only for an invalid address), so apps can reach someone before their first sign-in; email sign-in itself uses it too.
- **Discord activity (`discord-activity` Cargo feature, off by default on `webapp-server`, `webapp-client` and `webapp-common`):** gates `POST /api/auth/discord` (`activity.rs`), the bearer branch of `Auth` (and its CSRF exemption), `SessionKind::Activity`, `ACTIVITY_SESSION_TTL_SECS`, the `DiscordLogin*` types, and on the client the SDK snippet, activity mode in `<AuthGate>` and the bearer token in the API helpers. The Discord OAuth core (`discord.rs`: code exchange, `users/@me`; `account::find_or_create_by_discord`; `FD`; `Account.discord_id`) stays unconditional, because Discord web sign-in (`discord_web.rs`) shares it.
- **CSRF rule (enforced in `Auth`):** cookie-authenticated requests with a non-GET/HEAD/OPTIONS method must send `Content-Type: application/json`, otherwise 403. Clients must send JSON (even `{}`) on every write.
- **Redis record prefixes (2 characters):** `F*` is reserved for the framework (all of them live in `keys.rs`, listed in `FRAMEWORK_PREFIXES`; a unit test enforces 2 chars, `F`-first, unique). `A*`–`E*` are reserved for applications. Other first letters are unassigned (e.g. for reusable crates). Any new framework record type must use an unused `F?` code and be added to `FRAMEWORK_PREFIXES` and to the table in `docs/implementation-guide.md`. `Redis` helpers apply the `REDIS_KEY_PREFIX` namespace automatically; raw `command()` calls must build keys with `redis.key(..)`.
- `ApiError::Internal` logs the error and returns a generic 500. Never put error details in responses.
- **WebSockets (`ws` Cargo feature, off by default on `webapp-server`, `webapp-client` and `webapp-common`):** everything is behind `#[cfg(feature = "ws")]`, so apps without it build with no extra deps or endpoints. Apps `merge(webapp_server::ws_router())` (the ticket endpoint, kept out of `auth_router()` so it's visible in the app) and put `WsAuth(account)` **before** `WebSocketUpgrade` on their WS routes. `WsAuth` consumes `?ticket=` with `GETDEL` (ticket = `FW`, 30 s, stores the `Account` JSON, so it's one Redis call). Tickets are rate-limited to 20 per account per 60 s (`FT` counter, one atomic `EVAL`). A socket authenticates once at connect. App socket handlers must ignore empty text messages (the client's keepalive).

## Auth API Contract

| Endpoint | Success | Errors |
|---|---|---|
| `GET /api/auth/config` | 200 `AuthConfig` | — |
| `GET /api/auth/me` | 200 `Account` | 401 |
| `POST /api/auth/logout` | 204, clears session cookie | 403 (CSRF) |
| `POST /api/auth/discord {code}` (`discord-activity` feature) | 200 `{token, discord_access_token, account}` (bearer token, no cookie) | 400 empty code, 401 Discord rejected the code (`invalid_grant`), 404 Discord not configured, 500 other Discord failures incl. bad credentials (logged) |
| `POST /api/auth/email/start {email}` | 204, sets `pending_login` cookie | 400 bad email, 429 rate-limited (2 min per IP), 404 email login disabled |
| `POST /api/auth/email/confirm {code, auto}` | 200 `Account`, sets session cookie, clears `pending_login` | 410 code expired/used; 409 `auto` refused (not this browser, so the code is **not** consumed: show a "Finish signing in" button and retry with `auto: false`) |
| `POST /api/auth/discord/web/start` | 200 `{url}` (Discord's authorize page), sets `discord_state` cookie (10 min) | 404 Discord not configured |
| `POST /api/auth/discord/web/confirm {code, state}` | 200 `Account`, sets session cookie, clears `discord_state` | 400 state missing/mismatched (expired, or another browser) or empty code; 401 Discord rejected the code; 404 Discord not configured; 500 other Discord failures (logged). Always clears `discord_state`. |
| `POST /api/auth/google/start` | 200 `{url}` (Google's sign-in page), sets `google_state` cookie (10 min) | 404 Google not configured |
| `POST /api/auth/google/confirm {code, state}` | 200 `Account` (found, linked by trusted email, or created), sets session cookie, clears `google_state` | 400 state missing/mismatched, empty code, or ID-token nonce mismatch; 401 Google rejected the code; 404 Google not configured; 500 other Google failures incl. wrong `aud` (logged). Always clears `google_state`. |
| `POST /api/auth/ws-ticket` (`ws` feature, `ws_router()`) | 200 `{ticket}` (single-use, 30 s) | 401, 403 (CSRF), 429 (over 20 per account per minute) |

The emailed link is `{PUBLIC_BASE_URL}/?login_code=<code>`. The SPA reads the code and calls `confirm`.

**Discord and Google web sign-in** work the same way (shared code in `oauth.rs`; providers in `discord_web.rs`, `google.rs`): the SPA navigates to the `start` URL; the provider redirects to `{PUBLIC_BASE_URL}/?code=…&state=…` (or `?error=…&state=…`), the redirect URI used in both the authorize URL and the token exchange; the SPA strips the query and calls the provider's `confirm`, chosen by the state's `<provider>.` prefix. The server never redirects (trunk's dev proxy follows redirects). Each is enabled by its credentials alone (no Cargo feature), and `Config` then requires `PUBLIC_BASE_URL`.
- **Discord:** scope `identify`; the account is the `FD` identity's, shared with activity sign-in, and never matched to email.
- **Google:** scope `openid email profile`, `nonce` = state. The identity comes from the ID token in the token response, read without signature verification (Google sanctions this for a server that gets it straight from the token endpoint with its secret), after checking `aud` and `nonce`. Keyed by `FG<sub>`. **Email matching** (`account::find_or_create_by_google`): only when Google is authoritative (`email_verified` and `@gmail.com` or `hd` present; `google::trusted_email`) does it link to the `FE` account for that address, or claim `FE` for a new account. Otherwise it's a separate account with no email. Never loosen that rule: a stale third-party address would let someone take over an email account.

Email delivery is set by env: Resend if `RESEND_API_KEY` is set, else console output if `DEV_MODE=1`, else disabled. The example server serves with connect info so the rate limit sees the real peer IP locally (`Fly-Client-IP` on Fly).

## Framework API Conventions (`webapp-client`)

- Wrap the signed-in part of the app in `<AuthGate>`. It detects the mode (with `discord-activity`, a `frame_id` query param → Discord; otherwise always website), runs the matching sign-in flow, and renders its children only once signed in.
- Inside it, `use_auth()` returns `AuthContext {account: Signal<Account>, logout: Callback<()>}`.
- Call the app's own endpoints with `api_get::<T>(path)` / `api_post::<B, T>(path, &body)`. They attach the activity bearer token (if any), always send JSON (satisfying the CSRF rule), and map an empty/204 body to `null`, so `T = ()` works. Errors are `FetchError::Status(u16)` or `Network(String)`.
- `connect_ws(path, on_message)` (`ws` feature) opens an authenticated same-origin WebSocket and returns a `Copy` `WsConnection {status: Signal<WsStatus>, close_code, send(&str) -> bool, close(), reconnect()}`. It fetches a fresh ticket per attempt, reconnects with backoff (1 s up to 30 s with jitter, reset after 10 s stable, 30 s after a 429), stops on a 401 or when its owner is cleaned up, and sends `""` every 30 s as a keepalive under Fly's idle timeout. `close()` stops it and `reconnect()` restarts the same handle. A server close code in 4000–4999 also stops it (exposed as `close_code: Signal<Option<u16>>`), so servers stop a client that way rather than by refusing the upgrade (JS can't see a refused upgrade's status, so it retries). In dev, each WS route needs a `ws = true` proxy entry in `Trunk.toml`.
- `authenticate_discord_sdk()` and `is_discord_activity()` (`discord-activity` feature) are for apps that need Discord SDK commands beyond sign-in, or need to know the mode.
- In website mode `<AuthGate>` reads `/api/auth/config` and shows "Sign in with Discord" (`webapp-discord`, when `discord_client_id` is set) and "Sign in with Google" (`webapp-google`, when `google_sign_in`) buttons inside the `webapp-login` form. On `/` it treats `state` + `code`/`error` as a provider return, routed by the state's `discord.`/`google.` prefix, and `login_code` as an email link, so apps must not use those query names on their root page. Apps must style the Google button per Google's branding guidelines.
- The sign-in views are unstyled semantic HTML with `webapp-*` classes (`webapp-login`, `webapp-providers` (the provider buttons' group), `webapp-discord`, `webapp-google`, `webapp-error`, `webapp-status`); apps style them.

## Discord Activity: Known Quirks

All of this applies only to apps built with the `discord-activity` feature (the example enables it); website-only apps don't need the `Trunk.toml` settings below. The Discord activity proxy (`{clientId}.discordsays.com`) rewrites URLs in served files and enforces a strict CSP. These choices exist because of that:

- **`no_sri = true`** in `Trunk.toml`: the proxy rewrites URLs inside JS, which breaks trunk's SRI hashes.
- **`no_autoreload = true`** in `Trunk.toml`: trunk's reload WebSocket is blocked by the CSP.
- **Vendored Discord SDK:** CSP blocks external URLs that aren't configured URL mappings, so the SDK is never loaded from a CDN. `crates/webapp-client/js/discord.js` is `bridge.src.js` + `@discord/embedded-app-sdk@2.5.0`, bundled into one committed file (regeneration steps in `js/README.md`). It's loaded as a **wasm-bindgen snippet** (`#[wasm_bindgen(module = "/js/discord.js")]`): copied into `dist/snippets/…` and imported with a relative path, so apps get it through the crate dependency with no `index.html` changes.
- **Bearer token, not cookies, in activity mode:** cookies through the proxy require `SameSite=None; Partitioned` and are unreliable. The activity re-authorizes on each launch (`prompt: "none"`) and keeps its token in memory.
- **Mode detection:** a `frame_id` query param (added by Discord at launch) means activity mode.
- **Server-side verification:** never trust identity data from the Discord client; the server does the code exchange and the `users/@me` lookup itself.
