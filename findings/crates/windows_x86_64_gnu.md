# crates.io divergence: windows_x86_64_gnu 0.53.1

- package: windows_x86_64_gnu
- version: 0.53.1
- source_ref: https://github.com/microsoft/windows-rs@d468916ac27a36fb8a12bafc1bf5c0ec2fe92238
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin d468916ac27a36fb8a12bafc1bf5c0ec2fe92238 && git checkout FETCH_HEAD; cd crates/targets/x86_64_gnu; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/windows_x86_64_gnu-0.53.1.crate
- diff_summary: published 9c3842cdd74a865a8066ab39c8a7a473c0778a3f29370b5fd6b4b9aa7df4a499 vs rebuilt 4de413c1e3742d6662bfdbea6a5406b8266d1afbd6bda370e634a3d3246858fe; changed=0 missing=0 extra=0; order_same=True
- evidence: vcs_sha1=d468916ac27a36fb8a12bafc1bf5c0ec2fe92238 dirty=None checked_out=d468916ac27a36fb8a12bafc1bf5c0ec2fe92238 used_tag=None path_in_vcs=crates/targets/x86_64_gnu rust_version=1.60
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
