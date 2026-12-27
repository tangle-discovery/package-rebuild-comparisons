# crates.io divergence: itertools 0.16.0

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/rust-itertools/itertools@a5d38be019bdf7f56f41c9f6b37af38e51ad50c6
- published_sha256: de7aab33a5f321dcd218eee5771b2b5fab21fcc09c39b40b7e2adb8fd882bfe8
- rebuilt_sha256: 74eb3a36c122d3c3828e8b3f5f6b6056509989b81832303f82c63e6844da2b27
- one_command_rebuild: git fetch --depth 1 origin a5d38be019bdf7f56f41c9f6b37af38e51ad50c6 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/itertools-0.16.0.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
