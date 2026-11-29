# Public find-or-create account by email

**Status:** done

Fractal Gaming's admin screen grants create-game access by email, including to people who have never signed in (`fractal-gaming/docs/active-change/20261128-restrict-create-game.md`). Its grants are keyed by account id, as the implementation guide requires, so the app needs the account for an email to exist before its first sign-in. Apps may not write `F*` keys, and the framework's `account::find_or_create_by_email` is `pub(crate)`. Make it public, so an app can find or create the account that email sign-in will use for an address.

## Clarifications

**Question:** A second public function next to the crate-private one, or the existing one made public?
**Decision:** The existing one made public, so there's one function. It normalizes its input the way sign-in does (`email::normalize_email`) and returns `Result<Option<Account>>`: `Ok(None)` for an address sign-in would reject, like `find_by_email`. Normalizing an already normalized address changes nothing, so the internal callers (email sign-in, the live tests) just unwrap the `Option`.

**Question:** Does the session cache need updating?
**Decision:** No. A new account has no sessions, and an existing one is returned unchanged.

## Implementation Plan

**Files to modify:**
- `crates/webapp-server/src/account.rs`: `find_or_create_by_email` becomes `pub`, takes any address, normalizes it, and returns `Ok(None)` when it's invalid. Its doc says what apps use it for, and that the account is exactly the one a later email sign-in (or a Google sign-in Google is authoritative for) reaches.
- `crates/webapp-server/src/email.rs`: the sign-in call site handles the `Option` (the stored login email is always normalized, so `None` is an internal error).
- `crates/webapp-server/src/live_tests.rs`: the existing calls unwrap the `Option`; `find_account_by_email` also checks that an un-normalized address creates the normalized account, that a second call finds it again, and that an invalid address gives `None` and creates nothing.
- `docs/implementation-guide.md`: next to "Finding an account by email", describe `find_or_create_by_email` (e.g. an admin granting access before the person signs in; it leaves an account that's never signed in to).
- `CLAUDE.md`: the public account API line mentions it; Fractal Gaming in **Apps Built on the Framework** if it's not there.
- `Cargo.toml`: `version = "0.6.0"` (a new public function).

**Approach:**
Smallest change: widen the existing function rather than add a wrapper. It's a minor version, because the public API grows and nothing public changes.

**Risks / things to watch for:**
- Committing, tagging `v0.6.0` and pushing happen only when the user asks. `v0.6.0` would also carry the unpushed commit `db7e89a` ("General cleanup").
- Fractal Gaming builds against this through its local `.cargo/config.toml` patch until the tag exists.

## User Feedback

Tested through Fractal Gaming's admin screen (granting an email that had never signed in, then signing in with it): works. Released as `v0.6.0`.
