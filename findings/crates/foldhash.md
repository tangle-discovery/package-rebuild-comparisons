# crates.io divergence: foldhash 0.2.0

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/orlp/foldhash@8f878c636fda9c9e93384824ea45e06d03f009f5
- published_sha256: 77ce24cb58228fbb8aa041425bb1050850ac19177686ea6e0f41a70416f56fdb
- rebuilt_sha256: d827f0f4815f18abd5a8082643df2178d0e25d49b669a9c0ac2cdde10ea6c056
- one_command_rebuild: git fetch --depth 1 origin 8f878c636fda9c9e93384824ea45e06d03f009f5 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/foldhash-0.2.0.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
