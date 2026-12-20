# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [0.2.0] - 2026-12-20

### Changed
- Depends on swift-jsonpointer 1.0 (was 0.x), so the package can share a build with the rest of the ecosystem (RFC-0054). In SwiftPM, `from: "0.1.0"` stops below 1.0.0. The 1.0 APIs match the last 0.x, so nothing else changes.
- Minimum toolchain raised to Swift 6.4 (`swift-tools-version: 6.4`), per [RFC-0044](https://github.com/bare-swift/bare-swift/blob/main/rfcs/0044-swift-6.4-toolchain-floor.md). CI now builds and tests on Swift 6.4 on macOS and Linux. No source or API changes.

## [0.1.0] - 2026-05-10

### Added
- `JSONPatch` value type — Sendable, Equatable; carries an ordered array of `Operation`s.
- `JSONPatch.Operation` enum — six cases covering the full RFC 6902 operation set: `add`, `remove`, `replace`, `move`, `copy`, `test`.
- `JSONPatch.parse(_ source: String) throws(JSONPatchError) -> JSONPatch` and `JSONPatch.parse(_ document: JSONValue) throws(JSONPatchError) -> JSONPatch` — patch-document parsing.
- `JSONPatch.serialized() -> JSONValue` — round-trip back to the patch document form.
- `JSONPatch.apply(to: inout JSONValue) throws(JSONPatchError)` — **atomic** application: works on a copy, only assigns back on full success. Partial application never happens.
- Per-operation semantics:
  - `add` supports the `-` token for array append; insert vs. replace on object members per RFC 6902 § 4.1.
  - `remove`, `replace` require the path to exist.
  - `move`/`copy` resolve `from`, then operate on `path`.
  - `test` uses `JSONValue` structural equality (numeric integers and doubles compare equal when they hold the same number).
- `JSONPatchError` typed-throws enum with operation-index metadata for surfacing failures inside long patches.
- 40 tests across 10 suites covering: patch document parsing (six op types, missing fields, unknown ops, invalid pointers); per-op apply (8 add cases, 4 remove, 3 replace, 3 move, 2 copy, 3 test); atomicity (failure leaves input unchanged); round-trip serialize; and four canonical RFC 6902 Appendix-A examples.

### Dependencies
- `swift-json` 0.1.0 — `JSONValue` representation.
- `swift-jsonpointer` 0.1.0 — RFC 6901 path tokens.

### Limitations (out of scope for v0.1)
- JSON Merge Patch (RFC 7396) — different format; ship as separate package if asked.
- Streaming application against a delta source.
- `Codable` bridging — same Foundation-free / non-Codable differentiator as the rest of the format tier.
