# crates.io divergence: tracing 0.1.45

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/tokio-rs/tracing@d7c901a60ce5a4f4875c4952d14c9d32ca71a71c
- published_sha256: 9261c4c33832b1ab2d4467efefbcb48b616461db0bc85dbbb398ef8058d71e77
- rebuilt_sha256: 35b3d1f82c789de49c87e283f616f6e9cffc361a3bf46575a879d881cbfd9004
- one_command_rebuild: git fetch --depth 1 origin d7c901a60ce5a4f4875c4952d14c9d32ca71a71c && git checkout FETCH_HEAD; cd tracing; cargo package --no-verify --allow-dirty; sha256sum target/package/tracing-0.1.45.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
