# crates.io divergence: tinyvec 1.13.3

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/Lokathor/tinyvec@e343bbbb5a6594c9d57de718e6f232e6c0115dcb
- published_sha256: fd3ca314f692efd6c868f8408f53fe444634a845f96c028b97d35f6a1f79f0ee
- rebuilt_sha256: 496c61d73d4a20158b29f605d37faa31c71116bbe408f9b3a8f3ec61aed695af
- one_command_rebuild: git fetch --depth 1 origin e343bbbb5a6594c9d57de718e6f232e6c0115dcb && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/tinyvec-1.13.3.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
