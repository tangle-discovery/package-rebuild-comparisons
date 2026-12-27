# crates.io divergence: generic-array 1.4.5

- package: generic-array
- version: 1.4.5
- source_ref: https://github.com/fizyk20/generic-array.git@6b6c76f39994a8752686dd2d09408ad4a08c320c
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: line_ending
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin 6b6c76f39994a8752686dd2d09408ad4a08c320c && git checkout FETCH_HEAD; cd .; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/generic-array-1.4.5.crate
- diff_summary: published 337d46834ee672ab3e48caca2cb0c78cc174fb12b3a68d0d88f99a0519a5e36e vs rebuilt f4063acfa6e7247f1352045fe5c7bef5d18797a143b3d0ae78958fd16451c301; changed=28 missing=0 extra=0; order_same=True
- changed_files: generic-array-1.4.5/CHANGELOG.md(10860B vs 10657B); generic-array-1.4.5/Cargo.lock(26474B vs 26540B); generic-array-1.4.5/Cargo.toml.orig(3074B vs 2994B); generic-array-1.4.5/LICENSE(1107B vs 1087B); generic-array-1.4.5/README.md(5639B vs 5497B); generic-array-1.4.5/src/arr.rs(4245B vs 4126B); generic-array-1.4.5/src/compat/generic_array_0_14.rs(3555B vs 3453B); generic-array-1.4.5/src/compat/hybrid_array_0_4.rs(3884B vs 3767B)
- evidence: vcs_sha1=6b6c76f39994a8752686dd2d09408ad4a08c320c dirty=None checked_out=6b6c76f39994a8752686dd2d09408ad4a08c320c used_tag=None path_in_vcs=. rust_version=1.65
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
