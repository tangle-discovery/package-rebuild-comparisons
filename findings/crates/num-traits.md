# crates.io divergence: num-traits 0.2.19

- package: num-traits
- version: 0.2.19
- source_ref: https://github.com/rust-num/num-traits@7ec3d41d39b28190ec1d42db38021107b3951f3a
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: toolchain_version
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin 7ec3d41d39b28190ec1d42db38021107b3951f3a && git checkout FETCH_HEAD; cd .; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/num-traits-0.2.19.crate
- diff_summary: published 071dfc062690e90b734c0b2273ce72ad0ffa95f0c74596bc250dcfd960262841 vs rebuilt 2a7cbfbe77995e8839e6e3d2fca44faab843520e145434815c81593f7a0ac8b4; changed=1 missing=0 extra=1; order_same=False
- changed_files: num-traits-0.2.19/Cargo.toml(1296B vs 1482B)
- extra_in_rebuild: num-traits-0.2.19/Cargo.lock
- evidence: vcs_sha1=7ec3d41d39b28190ec1d42db38021107b3951f3a dirty=None checked_out=7ec3d41d39b28190ec1d42db38021107b3951f3a used_tag=None path_in_vcs=. rust_version=1.60
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
