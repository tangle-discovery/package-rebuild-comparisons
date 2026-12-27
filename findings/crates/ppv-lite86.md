# crates.io divergence: ppv-lite86 0.2.21

- package: ppv-lite86
- version: 0.2.21
- source_ref: https://github.com/cryptocorrosion/cryptocorrosion@000a6cd6bbcb0b091381dc5f8fe6d6efa480b818
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: toolchain_version
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin 000a6cd6bbcb0b091381dc5f8fe6d6efa480b818 && git checkout FETCH_HEAD; cd utils-simd/ppv-lite86; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/ppv-lite86-0.2.21.crate
- diff_summary: published 85eae3c4ed2f50dcfe72643da4befc30deadb458a9b590d720cde2f2b1e97da9 vs rebuilt 02e38ebc163a4ab246df20c91751fc4809cc1f607c78b3837ddaccaf20cc9820; changed=1 missing=0 extra=1; order_same=False
- changed_files: ppv-lite86-0.2.21/Cargo.toml(1223B vs 1239B)
- extra_in_rebuild: ppv-lite86-0.2.21/Cargo.lock
- evidence: vcs_sha1=000a6cd6bbcb0b091381dc5f8fe6d6efa480b818 dirty=None checked_out=000a6cd6bbcb0b091381dc5f8fe6d6efa480b818 used_tag=None path_in_vcs=utils-simd/ppv-lite86 rust_version=1.61
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
