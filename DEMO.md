# Revision mapping & packaging notes

- Upstream repository: `https://github.com/hickory-dns/hickory-dns`
- Upstream PR: `#4053` (`Remove cfg guard on ZoneHandler::metrics_label()`, backport of `#3611` to `release/0.26`)
- Upstream parent (base): `232ca6545e6d274411f7836b45a4845c8db9cc11`
- Upstream commit (candidate): `12e39a12c12c3ba58c63b4720bbcbbddfdecda4e` (`2026-10-08T16:11:00Z`)
- Published release containing change: `hickory-server` `0.26.4` (`2026-11-24T15:39:08Z`)
- Upstream report: `https://github.com/hickory-dns/hickory-dns/issues/4223`
- Downstream consumer: `iroh-dns-server` (`n0-computer/iroh` at `4c12b0f7bc8560117beb4940d3fbea94a0f88680`, fixed in `#4714` / `185ccf572691326eee2fb4ce2e11a12acc0f3aa6`)

## Standalone packaging

`crates/server/` was copied out of the `hickory-dns` workspace. `Cargo.toml` uses the published `hickory-server 0.26.3` registry manifest with `[dev-dependencies]` omitted (no `test-support` path crate needed). `crates/server/Cargo.toml` itself did not change between `v0.26.3` and `12e39a12c12c`.
The PR branch removes `#[cfg(feature = "metrics")]` from the same 7 files under `src/` as upstream PR #4053 (`blocklist.rs`, `file.rs`, `forwarder.rs`, `in_memory/mod.rs`, `recursor.rs`, `sqlite/mod.rs`, and `zone_handler/mod.rs`).
