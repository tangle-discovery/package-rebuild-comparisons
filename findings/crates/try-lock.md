# crates.io divergence: try-lock 0.2.5

- package: try-lock
- version: 0.2.5
- source_ref: https://github.com/seanmonstar/try-lock@fd160ecd9105e8afcc43dbea450a0ef6e5128cce
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: toolchain_version
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin fd160ecd9105e8afcc43dbea450a0ef6e5128cce && git checkout FETCH_HEAD; cd .; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/try-lock-0.2.5.crate
- diff_summary: published e421abadd41a4225275504ea4d6566923418b7f05506fbc9c0fe86ba7396114b vs rebuilt 4752104a8bb828286874b7a46a3fc9df3a7ba2289040b252c8b0c3c36c345887; changed=1 missing=0 extra=1; order_same=False
- changed_files: try-lock-0.2.5/Cargo.toml(902B vs 1053B)
- extra_in_rebuild: try-lock-0.2.5/Cargo.lock
- evidence: vcs_sha1=fd160ecd9105e8afcc43dbea450a0ef6e5128cce dirty=None checked_out=fd160ecd9105e8afcc43dbea450a0ef6e5128cce used_tag=None path_in_vcs=. rust_version=None
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
