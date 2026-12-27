# crates.io divergence: futures-task 0.3.34

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/rust-lang/futures-rs@705e6b5c0f06535b1aac1cb1989a172b3d45be8c
- published_sha256: cd417de3d1d015fc3bfd2b1ea46dfc7bab72ef86f1cc7cc9c78e728b34a6d1fd
- rebuilt_sha256: b5a315223cc0fa94de8a8439c39ddfcffc8c5a2c23df83c6636d9f9736562758
- one_command_rebuild: git fetch --depth 1 origin 705e6b5c0f06535b1aac1cb1989a172b3d45be8c && git checkout FETCH_HEAD; cd futures-task; cargo package --no-verify --allow-dirty; sha256sum target/package/futures-task-0.3.34.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
