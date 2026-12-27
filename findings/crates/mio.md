# crates.io divergence: mio 1.2.6

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/tokio-rs/mio@b6b7167781c1e6627d68896793782ed19d4064fe
- published_sha256: 2cdc282e00476816b4c0672d24e3cbf09caf9fef4916d8910fd9ffcefaebdc0b
- rebuilt_sha256: 9ad86012f1b1213a7687154274eda8cee1af52e210cddc1ca1e43c365424f2c7
- one_command_rebuild: git fetch --depth 1 origin b6b7167781c1e6627d68896793782ed19d4064fe && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/mio-1.2.6.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
