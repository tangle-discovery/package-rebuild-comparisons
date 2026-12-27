# crates.io divergence: parking_lot 0.13.0

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/Amanieu/parking_lot@1a5c3dd5c328b574234082e3ae4d8de078090d87
- published_sha256: a9cf937ca4e1d0b7578784559063422fc39ae7c5a00f02471f2614d5486fd226
- rebuilt_sha256: 7b35f18598cf655669cc58b1daee745c1de4a043d60053f3c65e86c83f5ff5fb
- one_command_rebuild: git fetch --depth 1 origin 1a5c3dd5c328b574234082e3ae4d8de078090d87 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/parking_lot-0.13.0.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
