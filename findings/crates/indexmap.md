# crates.io divergence: indexmap 2.15.0

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/indexmap-rs/indexmap@ddc939061a3edc33f5e4d55645b0385631e81dcd
- published_sha256: 79f7d9f3c5adb32b20c91a75e49ba642d67cf8a0c3df7432e685f2bfefa14b78
- rebuilt_sha256: e68510049ab6ee7d820dad555f00e50946f4439c457aca38be81665a1e8a1d0d
- one_command_rebuild: git fetch --depth 1 origin ddc939061a3edc33f5e4d55645b0385631e81dcd && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/indexmap-2.15.0.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
