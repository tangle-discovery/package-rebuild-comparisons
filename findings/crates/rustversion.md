# crates.io divergence: rustversion 1.0.23

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/dtolnay/rustversion@3a7c76605450b9a7299c6502a421909de9126a59
- published_sha256: cf54715a573b99ac80df0bc206da022bcd442c974952c7b9720069370852e21f
- rebuilt_sha256: 1f46514075d889cee3939bd76ce4d89eee885bccc5093625084c0baca0cff3e8
- one_command_rebuild: git fetch --depth 1 origin 3a7c76605450b9a7299c6502a421909de9126a59 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/rustversion-1.0.23.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
