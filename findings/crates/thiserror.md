# crates.io divergence: thiserror 2.0.21

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/dtolnay/thiserror@b1827ee06f81a7d7f954e676771e19a97f9f8e3b
- published_sha256: 09e52cb86a36cede5cb101bf8908837b3e4c6e5e59fe7fd85c23fb56200d189e
- rebuilt_sha256: ae4ecb64d042349a5a68864c7317e0716d831ad0b76ed882d18813baf0670eda
- one_command_rebuild: git fetch --depth 1 origin b1827ee06f81a7d7f954e676771e19a97f9f8e3b && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/thiserror-2.0.21.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
