# crates.io divergence: percent-encoding 2.3.2

- package: percent-encoding
- version: 2.3.2
- source_ref: https://github.com/servo/rust-url/@91377f48bf35011d042aa5abef9e7f2a0a625aaa
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: toolchain_version
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin 91377f48bf35011d042aa5abef9e7f2a0a625aaa && git checkout FETCH_HEAD; cd percent_encoding; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/percent-encoding-2.3.2.crate
- diff_summary: published 9b4f627cb1b25917193a259e49bdad08f671f8d9708acfd5fe0a8c1455d87220 vs rebuilt 1ca230c2a2b398e4d0a2d3e984bdf4ef23ecd51479ad2e33917df3186120b3d1; changed=4 missing=0 extra=0; order_same=True
- changed_files: percent-encoding-2.3.2/.cargo_vcs_info.json(129B vs 110B); percent-encoding-2.3.2/Cargo.lock(160B vs 147B); percent-encoding-2.3.2/Cargo.toml(1056B vs 1056B); percent-encoding-2.3.2/Cargo.toml.orig(415B vs 415B)
- evidence: vcs_sha1=91377f48bf35011d042aa5abef9e7f2a0a625aaa dirty=True checked_out=91377f48bf35011d042aa5abef9e7f2a0a625aaa used_tag=None path_in_vcs=percent_encoding rust_version=1.51
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
