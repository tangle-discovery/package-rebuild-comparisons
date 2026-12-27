# crates.io divergence: semver 1.0.28

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/dtolnay/semver@7625c7aa3f0e8ba21e099d1765bcebcb72aa8816
- published_sha256: 8a7852d02fc848982e0c167ef163aaff9cd91dc640ba85e263cb1ce46fae51cd
- rebuilt_sha256: 3df4283824f97041e3b1b55c233e4b7f76de3435eaecc13724cf07975243d1c0
- one_command_rebuild: git fetch --depth 1 origin 7625c7aa3f0e8ba21e099d1765bcebcb72aa8816 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/semver-1.0.28.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
