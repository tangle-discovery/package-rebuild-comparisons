# crates.io divergence: windows-targets 0.53.5

- package: windows-targets
- version: 0.53.5
- source_ref: https://github.com/microsoft/windows-rs@32c3144490c016fe496a0aed769bce60987a2e9d
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin 32c3144490c016fe496a0aed769bce60987a2e9d && git checkout FETCH_HEAD; cd crates/libs/targets; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/windows-targets-0.53.5.crate
- diff_summary: published 4945f9f551b88e0d65f3db0bc25c33b8acea4d9e41163edf90dcd0b19f9069f3 vs rebuilt 42aa3df831910f9d3c6c9daa7f99833a0077e1cebbeb9bd429c0c031a4c31ca5; changed=0 missing=0 extra=0; order_same=True
- evidence: vcs_sha1=32c3144490c016fe496a0aed769bce60987a2e9d dirty=None checked_out=32c3144490c016fe496a0aed769bce60987a2e9d used_tag=None path_in_vcs=crates/libs/targets rust_version=1.60
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
