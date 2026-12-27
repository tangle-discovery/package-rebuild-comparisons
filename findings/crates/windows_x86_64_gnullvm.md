# crates.io divergence: windows_x86_64_gnullvm 0.53.1

- package: windows_x86_64_gnullvm
- version: 0.53.1
- source_ref: https://github.com/microsoft/windows-rs@d468916ac27a36fb8a12bafc1bf5c0ec2fe92238
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin d468916ac27a36fb8a12bafc1bf5c0ec2fe92238 && git checkout FETCH_HEAD; cd crates/targets/x86_64_gnullvm; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/windows_x86_64_gnullvm-0.53.1.crate
- diff_summary: published 0ffa179e2d07eee8ad8f57493436566c7cc30ac536a3379fdf008f47f6bb7ae1 vs rebuilt 51443948912e4c3d4fe6a479b40fafeed656013df6472b729d09443c1b09839c; changed=0 missing=0 extra=0; order_same=True
- evidence: vcs_sha1=d468916ac27a36fb8a12bafc1bf5c0ec2fe92238 dirty=None checked_out=d468916ac27a36fb8a12bafc1bf5c0ec2fe92238 used_tag=None path_in_vcs=crates/targets/x86_64_gnullvm rust_version=1.60
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
