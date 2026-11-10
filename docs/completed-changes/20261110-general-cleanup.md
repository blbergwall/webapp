# General cleanup

**Status:** done

This project (`webapp`) has become fairly mature, with two projects based on it that have production deploys: Neverending Contrivance (`C:\Data\Dropbox\dev\rust\neverending-contrivance`) and Deep Space (`C:\Data\Dropbox\dev\rust\ds`). Given that, I would like to clean up some of the docs that still have wording from when this project was being developed and initially researched.

`CLAUDE.md` references `neverending-contrivance` (`C:\Data\Dropbox\dev\rust\neverending-contrivance`) as the project some of webapp's functions are based on. However, `neverending-contrivance` has just been converted to use this (`webapp`) framework, so that's not really true any more. The reference should probably say that Neverending Contrivance is an app based on the framework. It would probably be good to include a reference to Deep Space as another project based on the framework.
**Decision:** Replace **Related Projects** with **Apps Built on the Framework**, listing Neverending Contrivance (website only, `session_cache`, `find_by_email`) and Deep Space (`ws` + `discord-activity`) with their paths. Both pin a release tag and are the framework's real consumers, so they're the place to check how a public API or convention change lands. They're listed in `CLAUDE.md` only, not in the public `README.md`.

Also in `CLAUDE.md`, `full-rust` (`C:\Data\Dropbox\gopath\mod\github.com\blbrust\full-rust`) is listed as the basis for other features, but I believe this project has become more mature than that project, as it was really just a proof of concept. So I'm not sure the reference makes sense anymore.
**Decision:** Remove every `full-rust` reference: Related Projects, the "same fix as in `full-rust`" Defender note, and the "ported from `full-rust`" / "ported from `neverending-contrivance`" comments in `discord.rs` and `email.rs`. Git history and `docs/completed-research/` keep the provenance.

Anything else in `CLAUDE.md` that should be updated at this point?
**Decision:** Yes:
- "The ordered implementation plan is the set of change files in `docs/backlog-changes/` (changes 1–6)": that folder is empty now. Point to `docs/completed-changes/` and `docs/completed-research/` for the history of decisions instead.
- "In production, the URL mapping points at the deployed server (change 6)": drop the change reference.
- The Defender exclusion command's path is corrupted (`"<repo>\build"` was saved with a literal backspace character in place of `\b`). Fix it.
- **Deployment:** note that the `Dockerfile` pins trunk (musl download) and where the bump steps are.

The `Dockerfile` should have `ARG TRUNK_VERSION=0.21.14` updated to the latest version, like Deep Space and Neverending Contrivance; `TRUNK_SHA256` must also be updated. Does anything else need updating there? I might never deploy the example app to Fly.io again, but it should provide an accurate example for projects based on this framework.
**Decision:** Pin trunk 0.22.1 (the latest release), using the **musl** download (`TRUNK_SHA256=a1fe5cd6b053f5a76f66b598d296022a7f06f56def6013cc16cd6897d53f5363`, the same as Deep Space). The `gnu` download needs glibc 2.39 (checked from the binary's ELF version requirements), and the `rust:1-slim-bookworm` builder has glibc 2.36. Also bring over the improvements the apps made to their copies:
- `Dockerfile`: a comment to keep the pin in step with local `trunk --version`, the musl/glibc explanation, and the "No `--locked`" comment on `cargo build` (implementation guide §1 explains why).
- `.dockerignore`: also leave out `.claude` and `CLAUDE.md` (local tooling, like Deep Space).
- `fly.toml`: add `GOOGLE_*` to the secrets comment, note that a secret silently overrides `[env]`, and say that an app with `session_cache` or other in-memory state must stay on exactly one machine.

Side finding, not changed here: Neverending Contrivance's `Dockerfile` pins the `gnu` 0.22.1 download, which should fail on bookworm for the reason above, yet its cutover notes say the Fly build succeeded. Worth checking in that repo. Deep Space already uses the musl download. Tracked in `neverending-contrivance/docs/active-change/20261110-change-trunk-musl-download.md`.

What other docs should be updated to reflect the more mature nature of this project? Probably check over these:

- `README.md`
- `docs/implementation-guide.md`
- `docs/deploy.md`

**Decision:**
- `README.md`: version tags become a `vX.Y.Z` placeholder ("the latest release tag"), and "deployed to Fly.io" becomes "deploys to Fly.io". The apps aren't named.
- `docs/implementation-guide.md`: tags become the `vX.Y.Z` placeholder, and the `file:///C:/Data/Dropbox/...` example becomes a generic `file:///path/to/webapp`.
- `docs/deploy.md`: describe the musl trunk download, add a **Tool versions** note (how to bump trunk; Rust and `wasm-bindgen` need nothing), and in **Adapting for a new app** keep the `--ha=false` / one-machine rule for apps with `session_cache` or in-memory state.
- `.env.example`: the `PUBLIC_BASE_URL` comment also mentions Google.
- No release: the change touches only docs, comments and deploy templates, and apps copy templates from `main`.

## Implementation Plan

**Files to modify:**
- `CLAUDE.md`: project paragraph (history pointers instead of "changes 1–6"), **Apps Built on the Framework** in place of **Related Projects**, the Defender path fix without `full-rust`, drop "(change 6)", and a trunk pin note under **Deployment**.
- `Dockerfile`: trunk 0.22.1 musl with its checksum, and comments (pin in step with local trunk, why musl, no `--locked`).
- `.dockerignore`: add `.claude` and `CLAUDE.md`.
- `fly.toml`: comment updates (secrets list, secret-overrides-`[env]`, one machine with `session_cache`/in-memory state).
- `docs/deploy.md`: the Files table's trunk description, a **Tool versions** bullet, and an adapting step for one-machine apps.
- `docs/implementation-guide.md`: `vX.Y.Z` tag placeholder, generic `file://` path.
- `README.md`: `vX.Y.Z` tag placeholder, deploy wording.
- `.env.example`: mention Google in the `PUBLIC_BASE_URL` comment.
- `crates/webapp-server/src/discord.rs`, `crates/webapp-server/src/email.rs`: drop the "ported from" provenance from the module docs.

**Approach:**
Docs and comments only, plus the trunk pin. Copy the wording from the apps' `Dockerfile` / `fly.toml` / `deploy.md` where they already improved on the template, generalized for any app. `docs/completed-*` stay as they are (historical records).

**Risks / things to watch for:**
- The `Dockerfile` can't be built locally (no Docker), and no deploy will be run. The musl 0.22.1 download and checksum are already proven by Deep Space's production deploy, and the rest of the file is unchanged.
- `cargo build` / `cargo test` confirm the comment edits.
