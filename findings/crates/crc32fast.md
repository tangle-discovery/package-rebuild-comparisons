# crates.io divergence: crc32fast 1.5.6

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/srijs/rust-crc32fast@1cc840080a9f59b95018683890a0bf870fb64526
- published_sha256: fd9ae8fcb3ea71b0b26338b4ffb13006bb175de8fd07921089a906ce7e5e6945
- rebuilt_sha256: 0b810f2b7245fc94c5da824d7c6d66cdf6ab3ec251fb5d8adfebcf4473e0c1d8
- one_command_rebuild: git fetch --depth 1 origin 1cc840080a9f59b95018683890a0bf870fb64526 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/crc32fast-1.5.6.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
