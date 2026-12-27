# crates.io divergence: tower-service 0.3.3

- package: tower-service
- version: 0.3.3
- source_ref: https://github.com/tower-rs/tower@646804d77eebf072dac180cb5e1256b9ee7e0229
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: toolchain_version
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin 646804d77eebf072dac180cb5e1256b9ee7e0229 && git checkout FETCH_HEAD; cd tower-service; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/tower-service-0.3.3.crate
- diff_summary: published 8df9b6e13f2d32c91b9bd719c00d1958837bc7dec474d94952798cc8e69eeec3 vs rebuilt 8dcd11be49a1601dc862d25f76756de5fccf7c2354bec2b86e1789b66aee0044; changed=1 missing=0 extra=1; order_same=False
- changed_files: tower-service-0.3.3/Cargo.toml(1317B vs 1333B)
- extra_in_rebuild: tower-service-0.3.3/Cargo.lock
- evidence: vcs_sha1=646804d77eebf072dac180cb5e1256b9ee7e0229 dirty=None checked_out=646804d77eebf072dac180cb5e1256b9ee7e0229 used_tag=None path_in_vcs=tower-service rust_version=None
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
