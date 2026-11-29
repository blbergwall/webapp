# Live tests: no KEYS, and clean up on failure

**Status:** done

The live tests (`crates/webapp-server/src/live_tests.rs`, all `#[ignore]`) run against a real Upstash database, each test in a random `webapp-test:<hex>:` key namespace. They use `KEYS` in four places. `KEYS` walks every key in the database in one blocking call, and a key prefix doesn't make that any cheaper: the pattern is only a filter on the result. An app's live tests may share a database with that app's production data (Fractal Gaming does), so every run walks production's keys too. Fractal Gaming removed the same problem from its own live tests (`SCAN` there) by finding each test's keys from the data instead.

**Change:** the live tests never call `KEYS` or `SCAN`. Each test deletes exactly the keys it wrote, and does so even when it fails. Once this is done, neither the framework nor its tests scan the database.

**The four uses of `KEYS`:**
1. `cleanup`: `KEYS <prefix>*`, then a `DEL` per key. Every test calls it as its last line, so **a test that fails never cleans up**, and its keys stay in the database.
2. `account_find_or_create_and_race`: `KEYS <prefix>FA*`, to check that exactly one account record survives two concurrent creates (the loser's orphan is deleted).
3. `find_account_by_email`: `KEYS <prefix>FA*` (`count_accounts`), to check there are 2 accounts, before and after an invalid address creates nothing.
4. `email_login_flow`: `KEYS <prefix>FL*`, to find the login code `email::start` just issued, because the test can't see the email or the console link.

**To work out when planning:**
- How each test learns its keys. Most are known from the test's own inputs: identities (`FE<email>`, `FD<id>`, `FG<sub>`), accounts (`FA<id>` from the returned `Account`), sessions (`FS<token>`), login codes (`FL<code>`), rate-limit gates (`FR<ip>`) and the WebSocket ticket keys. A test-local list of the keys each test wrote may be simplest. Whatever is chosen, it shouldn't add anything to the framework's public API that apps don't need.
- The race test: the orphan account's id is random. One option: `find_or_create` builds the record from `make_account`'s returned `Account`, so the test's two closures could give fixed ids (e.g. `race-a`, `race-b`), and the test checks that exactly one of `FA<race-a>` and `FA<race-b>` exists.
- The account count: check the specific keys instead (the two created accounts exist; the invalid address returns `None` before any write, so there's no key to look for), or decide that the count adds nothing beyond that.
- The login code: the test needs the code without scanning for it. Options include a test-only way to capture what `EmailDelivery::Console` sends, or reading it from a response the test already gets. Prefer whichever changes the least production code.
- Cleanup on failure: run each test's body in a spawned task (or similar), then clean up, then re-raise any panic, as Fractal Gaming's `live` helper does.
- How to check that nothing is left behind without a scan (for example, a deliberate one-off `SCAN MATCH webapp-test:*` after a run, done by hand, not part of the tests).

**Clarifications:** none needed; the description settles the scope, and the open points are planning decisions (below).

## Implementation Plan

**Files to modify:**
- `crates/webapp-server/src/live_tests.rs` — every test runs through a new `live(config, |app, written| async move { .. })` helper; no `KEYS` anywhere.
- `crates/webapp-server/src/email.rs` — a `#[cfg(test)]` capture of the links `EmailDelivery::Console` "sends" (a crate-private static), so the email test reads its login code from there. Nothing changes in non-test builds.
- `CLAUDE.md` — the **Live Redis tests** paragraph: each test deletes exactly the keys it wrote, even when it fails, without scanning; how to check by hand that nothing is left.

**Approach:**
- **`Written`** (test-only): a cloneable `Arc<Mutex<Vec<String>>>` of the unprefixed keys a test wrote, with `add(prefix, rest)`. Keys known from the test's inputs (identities `FE<email>`, `FD<id>`, `FG<sub>`, the rate-limit gate `FRunknown`, fixed account ids) are added **before** the call that writes them; random ones (session tokens, login codes, WS tickets, `FT<account_id>`) right after the call returns them.
- **Accounts are found from the data:** the cleanup `GET`s each identity key it was given and adds the `FA<id>` it points to, so tests don't list account records, and a test that fails right after creating an account still cleans it up.
- **`live`** builds the `WebApp` (random `webapp-test:<hex>:` prefix, as now), runs the test body in `tokio::spawn`, then cleans up (one `DEL` of all keys, deduplicated), then re-raises the test's panic if it had one; a cleanup failure is reported after that, so it never hides the test's own message. `test_config()` returns the base config for the three tests that adjust it (session cache, console email).
- **Race test:** its two closures give fixed ids (`race-a`, `race-b`); `find_or_create` names the record after the returned `Account`, so the test checks that `EXISTS FArace-a FArace-b` is 1 and that the survivor is the returned account. Both are in `Written` up front.
- **Account count (`find_account_by_email`):** dropped. The lookups already show the two accounts exist and that a second call reuses one; for "an invalid address creates nothing" the test checks that `FEnot-an-email` doesn't exist (the key a missing validation would have claimed).
- **Login code:** the test takes the link `email::start` captured for `tester@example.com` and reads `login_code=` from it.
- **Checking for leftovers:** by hand, once after a run, a `SCAN … MATCH webapp-test:*` through the Upstash REST API. Not part of the tests.

**Risks / things to watch for:**
- `tokio::spawn` needs a `Send + 'static` future: test bodies own their `WebApp` and `Written` clones, and no `Mutex` guard is held across an `.await`.
- A key written by a call that then fails before returning its random key (e.g. a session created and the response not parsed) can still leak; that needs a broken framework and only random, TTL'd keys are affected.
- The console capture is global: tests filter it by their own address (only the email test uses console delivery).

## Verification

- `cargo test -p webapp-server` passes in all four feature combinations, with no warnings.
- Live tests (`-- --ignored`) pass with `ws,discord-activity` (9) and with no features (8).
- A `SCAN 0 MATCH webapp-test:* COUNT 1000` loop over the dev DB afterwards found no keys.
- A temporary live test (removed afterwards) that created an account and a session and then panicked failed with its own message, and the scan afterwards still found no `webapp-test:*` keys.
