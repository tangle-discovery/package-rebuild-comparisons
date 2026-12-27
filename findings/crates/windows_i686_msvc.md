# crates.io divergence: windows_i686_msvc 0.53.1

- package: windows_i686_msvc
- version: 0.53.1
- source_ref: https://github.com/microsoft/windows-rs@d468916ac27a36fb8a12bafc1bf5c0ec2fe92238
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin d468916ac27a36fb8a12bafc1bf5c0ec2fe92238 && git checkout FETCH_HEAD; cd crates/targets/i686_msvc; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/windows_i686_msvc-0.53.1.crate
- diff_summary: published 1e7ac75179f18232fe9c285163565a57ef8d3c89254a30685b57d83a38d326c2 vs rebuilt 1b2e9ca29750994f9e4d233668021b1bdad3e7cb9c273240b29b5a6f69e9bb17; changed=0 missing=0 extra=0; order_same=True
- evidence: vcs_sha1=d468916ac27a36fb8a12bafc1bf5c0ec2fe92238 dirty=None checked_out=d468916ac27a36fb8a12bafc1bf5c0ec2fe92238 used_tag=None path_in_vcs=crates/targets/i686_msvc rust_version=1.60
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
