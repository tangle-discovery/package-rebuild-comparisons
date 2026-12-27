# crates.io divergence: parking_lot_core 0.10.0

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/Amanieu/parking_lot@1a5c3dd5c328b574234082e3ae4d8de078090d87
- published_sha256: 9cfff060068cc18aa7815010fcaf80c68c7fb9e85fc7f5c0f9bf142c21d19826
- rebuilt_sha256: de503fd1c6f01b16f12f2b46015d8f4b425a677a7e56d3e3392c16c59ecb5c08
- one_command_rebuild: git fetch --depth 1 origin 1a5c3dd5c328b574234082e3ae4d8de078090d87 && git checkout FETCH_HEAD; cd core; cargo package --no-verify --allow-dirty; sha256sum target/package/parking_lot_core-0.10.0.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
