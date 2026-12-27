# crates.io divergence: utf8parse 0.2.2

- package: utf8parse
- version: 0.2.2
- source_ref: https://github.com/alacritty/vte@ebc4a4d7259678a8626f5c269ea9348dfc3e79b2
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: toolchain_version
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin ebc4a4d7259678a8626f5c269ea9348dfc3e79b2 && git checkout FETCH_HEAD; cd utf8parse; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/utf8parse-0.2.2.crate
- diff_summary: published 06abde3611657adf66d383f00b093d7faecc7fa57071cce2578660c9f1010821 vs rebuilt 7e3a8368853421850ac2430f7832fc0e2553562f9f4c7643860ba5f1df0fa07f; changed=1 missing=0 extra=1; order_same=False
- changed_files: utf8parse-0.2.2/Cargo.toml(1156B vs 1172B)
- extra_in_rebuild: utf8parse-0.2.2/Cargo.lock
- evidence: vcs_sha1=ebc4a4d7259678a8626f5c269ea9348dfc3e79b2 dirty=None checked_out=ebc4a4d7259678a8626f5c269ea9348dfc3e79b2 used_tag=None path_in_vcs=utf8parse rust_version=None
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
