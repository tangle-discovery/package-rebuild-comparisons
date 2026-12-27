# crates.io divergence: proc-macro2 1.0.107

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/dtolnay/proc-macro2@ed8a5497669cd63db33bf24646f261b012bbbc4a
- published_sha256: 985e7ec9bb745e6ce6535b544d84d6cd6f7ad8bd711c398938ae983b91a766d9
- rebuilt_sha256: 4da32c9499ec93d435aaad7b73c2c39f84ff536bc1daf44e7e70a69fc3f25681
- one_command_rebuild: git fetch --depth 1 origin ed8a5497669cd63db33bf24646f261b012bbbc4a && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/proc-macro2-1.0.107.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
