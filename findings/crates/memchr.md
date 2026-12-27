# crates.io divergence: memchr 2.8.4

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/BurntSushi/memchr@9a179612d1a534ccd33546b9b21b44cc4ab3dfa6
- published_sha256: 4566d79b1fa17cb1520b5ec00f8d8865b2121b8e2e27a6ebbac504f45d86eb36
- rebuilt_sha256: e2e369c8a56660ced4c5853c7ee8246014890ecef75d084f19bcb0c02de7b808
- one_command_rebuild: git fetch --depth 1 origin 9a179612d1a534ccd33546b9b21b44cc4ab3dfa6 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/memchr-2.8.4.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
