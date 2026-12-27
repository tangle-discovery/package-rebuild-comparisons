# crates.io divergence: ahash 0.8.17

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/tkaitchuck/ahash@36f6c8a5ddea73ddbb1b9a5db770211c171b0739
- published_sha256: ee2b2e91eb5db869ce567ad25f44ac14e1e3d1017d9866214b4314c108909860
- rebuilt_sha256: 456d56cca64f98848c2422a0ec6eaab23959193325c9a365664adb65db2e3b7f
- one_command_rebuild: git fetch --depth 1 origin 36f6c8a5ddea73ddbb1b9a5db770211c171b0739 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/ahash-0.8.17.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
