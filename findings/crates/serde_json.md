# crates.io divergence: serde_json 1.0.157

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/serde-rs/json@fb0e0849a5f39efdf2847519d762fd130ec9f290
- published_sha256: debc07d7854b58dfc9e9b75c1ed833dbc8fa7e5a1458fc0c7e33d217567eb9cc
- rebuilt_sha256: b08616abcdb30be1275d14375494158150715d2be5aa72c0fa6b1079eb14f23a
- one_command_rebuild: git fetch --depth 1 origin fb0e0849a5f39efdf2847519d762fd130ec9f290 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/serde_json-1.0.157.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
