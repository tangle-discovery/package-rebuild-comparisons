# crates.io divergence: num-bigint 0.5.1

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/rust-num/num-bigint@33c59ba44b7bdb09975b38a321b1b88c6a444005
- published_sha256: 93e7820bc0a80a0238e650327316f929ba18d5be054b647490a3a6a339f3e7c0
- rebuilt_sha256: b506883d24a8ad8bb7477ff309977a0da5289ef10d820f7014293a9121c0cd6a
- one_command_rebuild: git fetch --depth 1 origin 33c59ba44b7bdb09975b38a321b1b88c6a444005 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/num-bigint-0.5.1.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
