# crates.io divergence: lazy_static 1.5.1

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/rust-lang-nursery/lazy-static.rs@4c1b9a170c157d679592e2682b13cc780c1db814
- published_sha256: 20870f649af7073d53e38067b2a84312175d56ea15217e1b15bc83506ec50afb
- rebuilt_sha256: 8c462b3ecc73a62b36572224feebd488f55b65c0ecceb17f2afabda04192ee15
- one_command_rebuild: git fetch --depth 1 origin 4c1b9a170c157d679592e2682b13cc780c1db814 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/lazy_static-1.5.1.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
