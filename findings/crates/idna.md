# crates.io divergence: idna 1.1.0

- package: idna
- version: 1.1.0
- source_ref: https://github.com/servo/rust-url/@91377f48bf35011d042aa5abef9e7f2a0a625aaa
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: toolchain_version
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin 91377f48bf35011d042aa5abef9e7f2a0a625aaa && git checkout FETCH_HEAD; cd idna; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/idna-1.1.0.crate
- diff_summary: published 3b0875f23caa03898994f6ddc501886a45c7d3d62d04d2d90788d47be1b1e4de vs rebuilt 2f015aa87c76472beace0722aca8ef1e1f20f13b18a8df6a7538a4afb9cd7319; changed=4 missing=0 extra=0; order_same=True
- changed_files: idna-1.1.0/.cargo_vcs_info.json(117B vs 98B); idna-1.1.0/Cargo.lock(14299B vs 14105B); idna-1.1.0/Cargo.toml(1771B vs 1771B); idna-1.1.0/Cargo.toml.orig(933B vs 933B)
- evidence: vcs_sha1=91377f48bf35011d042aa5abef9e7f2a0a625aaa dirty=True checked_out=91377f48bf35011d042aa5abef9e7f2a0a625aaa used_tag=None path_in_vcs=idna rust_version=1.57
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
