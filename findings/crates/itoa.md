# crates.io divergence: itoa 1.0.19

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/dtolnay/itoa@9339ca99a43c550b5ee36e2afe524d1c90413461
- published_sha256: 3bd1574e617a9a6c1f8f8181bd7e841e1f20e4277607ef28945765188d6284d4
- rebuilt_sha256: 9a7288ca49da1038276ae939d2034e1cfe92777a79417dff1bd386800bbf3989
- one_command_rebuild: git fetch --depth 1 origin 9339ca99a43c550b5ee36e2afe524d1c90413461 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/itoa-1.0.19.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
