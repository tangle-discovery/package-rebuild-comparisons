# crates.io divergence: nix 0.32.0

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/nix-rust/nix@a823fa9a8af4813a35f4f3eaa98b9a5abeab9835
- published_sha256: 77730ed34f01f4990cb2ea67fec715ecebc6fab9a6396cf83c5529b13f581bdc
- rebuilt_sha256: 75121fe74e9f865ba6169041b3dbf86ff04734d8abb3b852cf7e5c35dd5c6b4a
- one_command_rebuild: git fetch --depth 1 origin a823fa9a8af4813a35f4f3eaa98b9a5abeab9835 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/nix-0.32.0.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
