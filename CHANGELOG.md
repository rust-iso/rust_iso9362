# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-06-29

### Added
- Initial release: the `BIC` type for parsing, validating and decomposing
  ISO 9362 Business Identifier Codes (BIC / SWIFT codes).
  - `BIC::parse` / `from_str` with a descriptive `ParseError`, plus the
    free functions `parse` (returns `Option<BIC>`) and `is_valid`.
  - Component accessors: `business_party_prefix` (alias `bank_code`),
    `country_code`, `business_party_suffix` (alias `location_code`),
    `branch_code`, `bic8`, `bic11`.
  - Helpers: `is_primary_office`, `is_test_bic`, `is_passive`.
- Optional `serde` support: `Serialize`/`Deserialize` for `BIC`, serialising to
  the canonical code string and deserialising case-insensitively via
  `BIC::parse`. Enable with `cargo add rust_iso9362 -F serde`.
- Optional `iso3166` feature adding `BIC::country()`, which resolves the
  embedded ISO 3166-1 alpha-2 country code via the `rust_iso3166` crate.
- `cli` feature gating the `iso9362` command-line tool (pulls in
  `prettytable-rs`).
- WebAssembly bindings (gated behind the `direct_wasm` cfg) and
  `scripts/build-wasm.sh` / `scripts/publish.sh` for building the npm package
  and releasing to crates.io + npm.
- `LICENSE` file (Apache-2.0).

[0.1.0]: https://github.com/rust-iso/rust_iso9362/releases/tag/0.1.0
