# crates.io divergence: crossbeam-deque 0.8.8

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/crossbeam-rs/crossbeam@2920c984290229ab4e0ca0452ef09e48a82063f3
- published_sha256: 622f3fc73690be383c7214310406f28a90e6edeadc3cea882f9d71e495b9711a
- rebuilt_sha256: 5a99579961dad157d24864617d62e8eaffee6f8dc033b06cd3a3553899d1d2dc
- one_command_rebuild: git fetch --depth 1 origin 2920c984290229ab4e0ca0452ef09e48a82063f3 && git checkout FETCH_HEAD; cd crossbeam-deque; cargo package --no-verify --allow-dirty; sha256sum target/package/crossbeam-deque-0.8.8.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
