# crates.io divergence: miniz_oxide 0.9.1

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/Frommi/miniz_oxide/tree/master/miniz_oxide@4e582392df3a739d2b0dfd2c537dc33e8942be38
- published_sha256: b63fbc4a50860e98e7b2aa7804ded1db5cbc3aff9193adaff57a6931bf7c4b4c
- rebuilt_sha256: c295206f17ab4abe07f31a3cf9a6c39edd8aef3e55785df26252cd43af3f822e
- one_command_rebuild: git fetch --depth 1 origin 4e582392df3a739d2b0dfd2c537dc33e8942be38 && git checkout FETCH_HEAD; cd miniz_oxide; cargo package --no-verify --allow-dirty; sha256sum target/package/miniz_oxide-0.9.1.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
