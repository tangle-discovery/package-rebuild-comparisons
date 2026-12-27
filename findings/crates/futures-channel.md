# crates.io divergence: futures-channel 0.3.34

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/rust-lang/futures-rs@705e6b5c0f06535b1aac1cb1989a172b3d45be8c
- published_sha256: b1f9e3d69d39e4862ffed03ed071a76f9a13ba1d9109d355b0f0aa6b15e393c4
- rebuilt_sha256: 342315e3efbc693d2fd0887ade513c4cf59b983de280d9f1f94bd27cac3c08fb
- one_command_rebuild: git fetch --depth 1 origin 705e6b5c0f06535b1aac1cb1989a172b3d45be8c && git checkout FETCH_HEAD; cd futures-channel; cargo package --no-verify --allow-dirty; sha256sum target/package/futures-channel-0.3.34.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
