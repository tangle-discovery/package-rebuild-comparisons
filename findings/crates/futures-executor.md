# crates.io divergence: futures-executor 0.3.34

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/rust-lang/futures-rs@705e6b5c0f06535b1aac1cb1989a172b3d45be8c
- published_sha256: 031b47cf1a3c6cc8bc2fc76cd437f521619387907d469316e7c0bc278f1f5432
- rebuilt_sha256: fee955daf4075130f559b0b19dbd28bc5cb90f8520a3bec5dfa24a66088e5d09
- one_command_rebuild: git fetch --depth 1 origin 705e6b5c0f06535b1aac1cb1989a172b3d45be8c && git checkout FETCH_HEAD; cd futures-executor; cargo package --no-verify --allow-dirty; sha256sum target/package/futures-executor-0.3.34.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
