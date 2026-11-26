# Changelog

## [Unreleased]

### Changed

- Add `sync-from --page-size` (1–500, default 100) and batch local writes to reduce sync overhead.
- Use finite HTTP deadlines, configurable with `--connect-timeout-secs`, `--read-timeout-secs`, and `--request-timeout-secs`.
- Import rows with identity or archive metadata through the portability API, preserving supported fields and rejecting unsupported fields.
- Bound search limits to 1–100 for the balanced retrieval profile.
- Update the pinned Rust toolchain to 1.94.1.
- Add the Apache 2.0 license.

### Fixed

- Make imports fail on invalid rows unless `--skip-bad` is set, and handle duplicate responses and ledger entries consistently across file paths.
- Require stable remote scans for `sync-from`, fetch vaulted memories individually, and validate redaction metadata before storing content.
- Preserve the server's `created` timestamp during synchronization.

### Security

- Refuse plaintext HTTP to non-loopback hosts unless `MNEMOS_ALLOW_INSECURE_TRANSPORT=1`; see README "Transport security".
- Validate and allowlist `sync-from` endpoints, pin resolved addresses, and disable redirects and proxy routing for sync requests.
- Validate local config permissions, restrict local database permissions, and harden API key masking.
- Upgrade dependencies to versions that carry the RustSec fixes for the advisories reported by `cargo deny check`, so the advisory check passes with an empty ignore list.

## [0.2.0] - 2026-05-05

### Added

- Added `--progress [N]` to `sync-from` and `import`.
- Added `--skip-bad` to `import`.

### Improved

- Stream JSONL imports line by line with an import ledger for rerun idempotency.
- Make `sync-from` report newly inserted rows while preserving paginated, idempotent sqlite upserts.
