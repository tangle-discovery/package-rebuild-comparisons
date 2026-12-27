# crates.io divergence: crossbeam-epoch 0.9.21

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/crossbeam-rs/crossbeam@2920c984290229ab4e0ca0452ef09e48a82063f3
- published_sha256: dc74980687109a3b14c72fd458107bf0baa1da1a1a805e178d15501ba9b86d9d
- rebuilt_sha256: 8217339ce219b727b9173efb8123771478ed24caf62f2741636f21510982a18a
- one_command_rebuild: git fetch --depth 1 origin 2920c984290229ab4e0ca0452ef09e48a82063f3 && git checkout FETCH_HEAD; cd crossbeam-epoch; cargo package --no-verify --allow-dirty; sha256sum target/package/crossbeam-epoch-0.9.21.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
