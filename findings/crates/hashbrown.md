# crates.io divergence: hashbrown 0.17.2

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/rust-lang/hashbrown@838464314d0fac9e797c9dc1da99e5a4c07c54ae
- published_sha256: 735eaa21a6a5ffb2e84362faaeb90c05ba8e19797ca30428478cb6ea3a4921bc
- rebuilt_sha256: c9ee2a3848fbef6c6e21209106dfa1baab2077157ed03ab49f16cfcdc488d0e8
- one_command_rebuild: git fetch --depth 1 origin 838464314d0fac9e797c9dc1da99e5a4c07c54ae && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/hashbrown-0.17.2.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
