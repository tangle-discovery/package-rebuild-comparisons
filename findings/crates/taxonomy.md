# crates.io cause taxonomy (proposed)

Scope: the pinned crates.io top 200 (2026-12-19). Rebuild = `cargo package --no-verify --allow-dirty` at the recorded `.cargo_vcs_info.json` git sha, cargo 1.99.1, source replacement to the local index proxy. Compared at two levels: the extracted file tree (per-file sha256) and the container bytes; on a container mismatch the uncompressed tar streams were also compared.

Headline: 74/200 byte-for-byte reproducible; 126/200 differ; **0 show a semantic code difference**. The single closest case is `generic-array` (source files differ only in CRLF vs LF line endings).

```csv
class,count,definition
"rebuilt_identical",74,"container bytes match the published .crate"
"dependency_version",94,"only the embedded Cargo.lock differs; cargo re-resolves dependencies against the live index at package time (the crates commit no lock or a stale one) - a non-hermetic build, not a code change"
"toolchain_version",19,"the cargo packer version changed the package: normalized Cargo.toml fields (autolib/autobins/build=false, [lib] section, keyword normalization), inclusion of a Cargo.lock the publisher did not include, and .cargo_vcs_info.json path_in_vcs"
"compression_metadata",10,"container bytes and the uncompressed tar streams differ only in tar member mtimes (publisher set generated-file mtimes to epoch 0, this cargo sets all to a fixed commit time); file contents identical"
"packaging_metadata_missing_generated",1,"the published .crate contains files absent from the tagged source (generated at build time)"
"line_ending",1,"source files in the published .crate use CRLF; the tagged source uses LF (publisher git autocrlf); content identical after line-ending normalization"
"source_ref_mismatch",1,"the recorded .cargo_vcs_info.json sha does not correspond to the published source (dirty tree / different version)"
```

## Notes on method and limits
- The registry does not record the cargo version. `rust-version` pins only rustc. A different cargo (our 1.99.1) normalizes Cargo.toml and sets archive mtimes differently, so `toolchain_version` and `compression_metadata` divergences may disappear with the publisher's cargo. We could not retry with another cargo (only 1.99.1 is installed here); the cause is inferred from the artifact bytes.
- `dependency_version` is independent of the cargo version: even the publisher's cargo, run today, would resolve newer semver-compatible dependency versions for the crates that do not commit a lock.
- `rebuilt_identical` includes crates with no dependencies (serde, cfg-if), crates whose embedded lock does not churn (e.g. the icu4x group), and any crate whose published Cargo.toml/lock the current cargo reproduces exactly.
