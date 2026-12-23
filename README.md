# Commitkin demo: `hickory-server` PR #4053

[Commitkin](https://www.commitkin.com) runs downstream tests against a library PR so maintainers can spot breakage before merging.

This repository supplies the standalone `hickory-server` crate from [`hickory-dns/hickory-dns`](https://github.com/hickory-dns/hickory-dns) to replay [PR #4053](https://github.com/hickory-dns/hickory-dns/pull/4053) (`232ca6545e6d` → `12e39a12c12c`), which removed `#[cfg(feature = "metrics")]` from `ZoneHandler::metrics_label()` without changing `Cargo.toml` dependencies or features.

The companion consumer repository [`commitkin/demo-iroh-dns-server`](https://github.com/commitkin/demo-iroh-dns-server) runs `iroh-dns-server`'s offline unit tests against this crate.

See [`DEMO.md`](DEMO.md) for revision mapping and packaging notes. This repository is a historical replay maintained by Commitkin and is not endorsed by or affiliated with Hickory DNS or Iroh.
