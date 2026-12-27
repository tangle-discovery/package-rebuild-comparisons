# crates.io divergence: nom 8.0.0

- package: nom
- version: 8.0.0
- source_ref: https://github.com/rust-bakery/nom@2cec1b3e4c9ccac62c902d60c00de6d1549ccbe1
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: toolchain_version
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin 2cec1b3e4c9ccac62c902d60c00de6d1549ccbe1 && git checkout FETCH_HEAD; cd .; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/nom-8.0.0.crate
- diff_summary: published df9761775871bdef83bee530e60050f7e54b1105350d6884eb0fb4f46c2f9405 vs rebuilt 4b6680eff5e69fedb90f0d35336430388daaa26524008df8d92ceb827c33a03f; changed=2 missing=0 extra=0; order_same=True
- changed_files: nom-8.0.0/Cargo.lock(10272B vs 9514B); nom-8.0.0/Cargo.toml(2967B vs 2983B)
- evidence: vcs_sha1=2cec1b3e4c9ccac62c902d60c00de6d1549ccbe1 dirty=None checked_out=2cec1b3e4c9ccac62c902d60c00de6d1549ccbe1 used_tag=None path_in_vcs=. rust_version=1.65.0
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
