# crates.io divergence: same-file 1.0.6

- package: same-file
- version: 1.0.6
- source_ref: https://github.com/BurntSushi/same-file@5799cd323b8eefd17a089c950dac113f66c89c9e
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: toolchain_version
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin 5799cd323b8eefd17a089c950dac113f66c89c9e && git checkout FETCH_HEAD; cd .; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/same-file-1.0.6.crate
- diff_summary: published 93fc1dc3aaa9bfed95e02e6eadabb4baf7e3078b0bd1b4d7b6b0b68378900502 vs rebuilt ccba9d921e748b8ec6741b64cc1b3fda1ce2deae42ed0f8112bdcb19e3f18bd6; changed=3 missing=0 extra=0; order_same=False
- changed_files: same-file-1.0.6/.cargo_vcs_info.json(74B vs 94B); same-file-1.0.6/Cargo.lock(2035B vs 1058B); same-file-1.0.6/Cargo.toml(1116B vs 1367B)
- evidence: vcs_sha1=5799cd323b8eefd17a089c950dac113f66c89c9e dirty=None checked_out=5799cd323b8eefd17a089c950dac113f66c89c9e used_tag=None path_in_vcs=. rust_version=None
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
