# crates.io divergence: windows_i686_gnu 0.53.1

- package: windows_i686_gnu
- version: 0.53.1
- source_ref: https://github.com/microsoft/windows-rs@d468916ac27a36fb8a12bafc1bf5c0ec2fe92238
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin d468916ac27a36fb8a12bafc1bf5c0ec2fe92238 && git checkout FETCH_HEAD; cd crates/targets/i686_gnu; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/windows_i686_gnu-0.53.1.crate
- diff_summary: published 960e6da069d81e09becb0ca57a65220ddff016ff2d6af6a223cf372a506593a3 vs rebuilt adc044d7eb049d5a8aa2f2b73c1a4cb6bcf683d4338dc701ad60f89d96f5a02f; changed=0 missing=0 extra=0; order_same=True
- evidence: vcs_sha1=d468916ac27a36fb8a12bafc1bf5c0ec2fe92238 dirty=None checked_out=d468916ac27a36fb8a12bafc1bf5c0ec2fe92238 used_tag=None path_in_vcs=crates/targets/i686_gnu rust_version=1.60
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
