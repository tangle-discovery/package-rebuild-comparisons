# crates.io divergence: digest 0.11.3

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/RustCrypto/traits@2fb9ed8922e244117040bb037a7d141a6a2b8228
- published_sha256: f1dd6dbb5841937940781866fa1281a1ff7bd3bf827091440879f9994983d5c2
- rebuilt_sha256: 3e1a8104f226b987d25c8c3da8f4e45a8fc64b787401164fd0477bb35ce37bc1
- one_command_rebuild: git fetch --depth 1 origin 2fb9ed8922e244117040bb037a7d141a6a2b8228 && git checkout FETCH_HEAD; cd digest; cargo package --no-verify --allow-dirty; sha256sum target/package/digest-0.11.3.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
