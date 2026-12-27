# crates.io divergence: httparse 1.10.1

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/seanmonstar/httparse@9f29e79f9832dbd0ae5220acb17c1866745bdecd
- published_sha256: 6dbf3de79e51f3d586ab4cb9d5c3e2c14aa28ed23d180cf89b4df0454a69cc87
- rebuilt_sha256: b5ae4b2f0e754ea772c7622cb9a91ff8db22c7e77976634a9736ff6a68572c6b
- one_command_rebuild: git fetch --depth 1 origin 9f29e79f9832dbd0ae5220acb17c1866745bdecd && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/httparse-1.10.1.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
