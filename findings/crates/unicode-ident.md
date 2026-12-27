# crates.io divergence: unicode-ident 1.0.27

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/dtolnay/unicode-ident@c1ac3afb721f3cea6527bc2255340a04d0de3ca0
- published_sha256: a2c754d6c33795a1c324727428e5a7dedb5b06195f9890bdbcba760d3e246563
- rebuilt_sha256: dea989163f55892441ce8b1d8c26e75a67b08a2df039d3662d4b4aef8cdff2dc
- one_command_rebuild: git fetch --depth 1 origin c1ac3afb721f3cea6527bc2255340a04d0de3ca0 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/unicode-ident-1.0.27.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
