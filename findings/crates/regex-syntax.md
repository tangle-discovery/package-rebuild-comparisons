# crates.io divergence: regex-syntax 0.8.12

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/rust-lang/regex@4226f214c56e584304520adb9080bcc4c792390e
- published_sha256: d902046e6a28a1e4c3cab97258a0ce11e994903f01c2d97a9447a0b3df85f4f6
- rebuilt_sha256: b3cbad26b0418d7231f3b29671e9624e3df7326ade1fb64c9d10c51e4f9ea6c0
- one_command_rebuild: git fetch --depth 1 origin 4226f214c56e584304520adb9080bcc4c792390e && git checkout FETCH_HEAD; cd regex-syntax; cargo package --no-verify --allow-dirty; sha256sum target/package/regex-syntax-0.8.12.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
