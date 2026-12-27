# crates.io divergence: thiserror-impl 2.0.21

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/dtolnay/thiserror@b1827ee06f81a7d7f954e676771e19a97f9f8e3b
- published_sha256: fe5197923287db20a58125f0bc85c062f7f2c892de97b18c356f9efb14b28524
- rebuilt_sha256: 6924481750a6bd68fed976b61dbe87614cca62df5ed97e4eb70e80e0c0214d62
- one_command_rebuild: git fetch --depth 1 origin b1827ee06f81a7d7f954e676771e19a97f9f8e3b && git checkout FETCH_HEAD; cd impl; cargo package --no-verify --allow-dirty; sha256sum target/package/thiserror-impl-2.0.21.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
