# crates.io divergence: slab 0.4.12

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/tokio-rs/slab@a1e4346070a48c936d808de75191dee5d01e433c
- published_sha256: 0c790de23124f9ab44544d7ac05d60440adc586479ce501c1d6d7da3cd8c9cf5
- rebuilt_sha256: 10bf73506869e6f987a16edf84c72ee55e2235adb3b4b181d8ab896a3ea55940
- one_command_rebuild: git fetch --depth 1 origin a1e4346070a48c936d808de75191dee5d01e433c && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/slab-0.4.12.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
