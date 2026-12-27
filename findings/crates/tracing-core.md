# crates.io divergence: tracing-core 0.1.37

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/tokio-rs/tracing@0f4fd7c8b86fc730cbfbcb5ac34e5d40e4e8a160
- published_sha256: 35ce68ad442924d0ecb5b35745e9f6c4acff2825ebb76cfccafacef9eed5315f
- rebuilt_sha256: fc1a7f5c7bb210d8c5b08187f8d8fe66135b496d769813598dddef2f5e09c10a
- one_command_rebuild: git fetch --depth 1 origin 0f4fd7c8b86fc730cbfbcb5ac34e5d40e4e8a160 && git checkout FETCH_HEAD; cd tracing-core; cargo package --no-verify --allow-dirty; sha256sum target/package/tracing-core-0.1.37.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
