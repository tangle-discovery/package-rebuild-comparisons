# crates.io divergence: heck 0.5.0

- package: heck
- version: 0.5.0
- source_ref: https://github.com/withoutboats/heck@070693322aee7c5c7fbee7c9964bf8d7d3a29c96
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: toolchain_version
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin 070693322aee7c5c7fbee7c9964bf8d7d3a29c96 && git checkout FETCH_HEAD; cd .; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/heck-0.5.0.crate
- diff_summary: published 2304e00983f87ffb38b55b444b5e3b60a884b5d30c0fca7d82fe33449bbe55ea vs rebuilt f61e088e353c0f6eedc63e984c5b785c1ff76f88d1286e52ae8f920721af62f0; changed=1 missing=0 extra=1; order_same=False
- changed_files: heck-0.5.0/Cargo.toml(892B vs 1039B)
- extra_in_rebuild: heck-0.5.0/Cargo.lock
- evidence: vcs_sha1=070693322aee7c5c7fbee7c9964bf8d7d3a29c96 dirty=None checked_out=070693322aee7c5c7fbee7c9964bf8d7d3a29c96 used_tag=None path_in_vcs=. rust_version=1.56
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
