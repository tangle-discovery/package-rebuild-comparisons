# crates.io divergence: wasi 0.14.7+wasi-0.2.4

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/bytecodealliance/wasi-rs@1df9d19d6993c78fa5e925792a04e45c0a9862d7
- published_sha256: 883478de20367e224c0090af9cf5f9fa85bed63a95c1abf3afc5c083ebc06e8c
- rebuilt_sha256: 3e529339cbc62049a966ce10677e99d26e2389c8b8d0f2fe4ef121f218f06c7a
- one_command_rebuild: git fetch --depth 1 origin 1df9d19d6993c78fa5e925792a04e45c0a9862d7 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/wasi-0.14.7+wasi-0.2.4.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
