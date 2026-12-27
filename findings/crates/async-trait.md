# crates.io divergence: async-trait 0.1.92

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/dtolnay/async-trait@82e7e9edd60f622294373a23c0ce9c0077ad0263
- published_sha256: 82f6aeea286b8eb4dd3431a1be1b59d290ace00f5bfd8e2a159bc2a05e2c1667
- rebuilt_sha256: 121cf59f46b35e90d49440351274677efcf591339f9ab438d288067a97da44c8
- one_command_rebuild: git fetch --depth 1 origin 82e7e9edd60f622294373a23c0ce9c0077ad0263 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/async-trait-0.1.92.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
