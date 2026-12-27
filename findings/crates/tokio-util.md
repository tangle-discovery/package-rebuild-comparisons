# crates.io divergence: tokio-util 0.7.20

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/tokio-rs/tokio@5ec9e6b8d5a7111fe9cd35a637bd8b4e4eb1e483
- published_sha256: e464cf451ba96ebfc6f9b6542f17ee8b8956e33f1e40d9690624e59d7a7f8a4b
- rebuilt_sha256: d72928659f0abac94c9864fd4c0bed02a1e32ad9a48a3cb89bf920efccb73b12
- one_command_rebuild: git fetch --depth 1 origin 5ec9e6b8d5a7111fe9cd35a637bd8b4e4eb1e483 && git checkout FETCH_HEAD; cd tokio-util; cargo package --no-verify --allow-dirty; sha256sum target/package/tokio-util-0.7.20.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
