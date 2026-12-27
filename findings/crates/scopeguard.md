# crates.io divergence: scopeguard 1.2.0

- package: scopeguard
- version: 1.2.0
- source_ref: https://github.com/bluss/scopeguard@bb988222848d39b0b9037b29da3a3a1eb05ebf4b
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: toolchain_version
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin bb988222848d39b0b9037b29da3a3a1eb05ebf4b && git checkout FETCH_HEAD; cd .; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/scopeguard-1.2.0.crate
- diff_summary: published 94143f37725109f92c262ed2cf5e59bce7498c01bcc1502d7b9afe439a4e9f49 vs rebuilt eca29f3e43399aaed7adc17a0c29c599a67799bb2cb78814b926c9f72af5c1a0; changed=2 missing=0 extra=0; order_same=True
- changed_files: scopeguard-1.2.0/Cargo.lock(154B vs 154B); scopeguard-1.2.0/Cargo.toml(1199B vs 1409B)
- evidence: vcs_sha1=bb988222848d39b0b9037b29da3a3a1eb05ebf4b dirty=None checked_out=bb988222848d39b0b9037b29da3a3a1eb05ebf4b used_tag=None path_in_vcs=. rust_version=None
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
