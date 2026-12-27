# crates.io divergence: serde_core 1.0.230

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/serde-rs/serde@0233d417233589e5429d6235cacdb93d738d543a
- published_sha256: 10d1b8f4d9b0d838d1d99669695e4f1624eee663c864b8082bf19e9ee97d9d28
- rebuilt_sha256: 6df641cac0531b7d4458ea658b5d0b5c4a127cfdd5c67e00a7e783161e93a77a
- one_command_rebuild: git fetch --depth 1 origin 0233d417233589e5429d6235cacdb93d738d543a && git checkout FETCH_HEAD; cd serde_core; cargo package --no-verify --allow-dirty; sha256sum target/package/serde_core-1.0.230.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
