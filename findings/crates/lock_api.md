# crates.io divergence: lock_api 0.5.0

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/Amanieu/parking_lot@1a5c3dd5c328b574234082e3ae4d8de078090d87
- published_sha256: 65d91b22da179613dcf4d6ec8349563f52a363f6849e03b00dd0a185ec4a59af
- rebuilt_sha256: c9cda5ff23a1694d170179332ca0e8848eed8285712da0da57069d2b6d890802
- one_command_rebuild: git fetch --depth 1 origin 1a5c3dd5c328b574234082e3ae4d8de078090d87 && git checkout FETCH_HEAD; cd lock_api; cargo package --no-verify --allow-dirty; sha256sum target/package/lock_api-0.5.0.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
