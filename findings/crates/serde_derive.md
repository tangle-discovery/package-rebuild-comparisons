# crates.io divergence: serde_derive 1.0.230

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/serde-rs/serde@0233d417233589e5429d6235cacdb93d738d543a
- published_sha256: b0ae7ca74a3d1f19b1f0505dd53c9be96d8f4b54175516764124da7422cfb85e
- rebuilt_sha256: 3b32017879e33ac7a04c5f5dcd7426e26a8eb9f81b563bfab4c129dada1c4d36
- one_command_rebuild: git fetch --depth 1 origin 0233d417233589e5429d6235cacdb93d738d543a && git checkout FETCH_HEAD; cd serde_derive; cargo package --no-verify --allow-dirty; sha256sum target/package/serde_derive-1.0.230.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
