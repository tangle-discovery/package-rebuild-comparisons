# crates.io divergence: rustc_version 0.4.1

- package: rustc_version
- version: 0.4.1
- source_ref: https://github.com/djc/rustc-version-rs@eeca449cca83e24150e46739e797aa82e9142809
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: toolchain_version
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin eeca449cca83e24150e46739e797aa82e9142809 && git checkout FETCH_HEAD; cd .; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/rustc_version-0.4.1.crate
- diff_summary: published cfcb3a22ef46e85b45de6ee7e79d063319ebb6594faafcf1c225ea92ab6e9b92 vs rebuilt 4a2bd3246ff0596fd40da5a42e7b64e0c6da6eac85b9e0cb1db6b22bd643a14e; changed=1 missing=0 extra=1; order_same=False
- changed_files: rustc_version-0.4.1/Cargo.toml(1108B vs 1124B)
- extra_in_rebuild: rustc_version-0.4.1/Cargo.lock
- evidence: vcs_sha1=eeca449cca83e24150e46739e797aa82e9142809 dirty=None checked_out=eeca449cca83e24150e46739e797aa82e9142809 used_tag=None path_in_vcs=. rust_version=1.32
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
