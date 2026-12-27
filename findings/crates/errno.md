# crates.io divergence: errno 0.3.15

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/lambda-fairy/rust-errno@4e3a9fc63211c0a958036dce5f9dbbeae54f8bc9
- published_sha256: e35d6e78f4cebb90e51d543db8fe41528851d6deeef6ef21ebd4bfdc1e784776
- rebuilt_sha256: 8ef5c68930b38890ad6d72fe1ced9c62a1dffd97b418b4567898b121d2c52b15
- one_command_rebuild: git fetch --depth 1 origin 4e3a9fc63211c0a958036dce5f9dbbeae54f8bc9 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/errno-0.3.15.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
