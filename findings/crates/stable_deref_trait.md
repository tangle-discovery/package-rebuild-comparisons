# crates.io divergence: stable_deref_trait 1.2.1

- package: stable_deref_trait
- version: 1.2.1
- source_ref: https://github.com/storyyeller/stable_deref_trait@30002b4228f7cdee309217b6bf6eee099dda0b00
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin 30002b4228f7cdee309217b6bf6eee099dda0b00 && git checkout FETCH_HEAD; cd .; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/stable_deref_trait-1.2.1.crate
- diff_summary: published 6ce2be8dc25455e1f91df71bfa12ad37d7af1092ae736f3a6cd0e37bc7810596 vs rebuilt 751e6bf6d31f606daa01934a7f2ded5a3cbcf79f2cae4e1e7273a596812a787d; changed=0 missing=0 extra=0; order_same=True
- evidence: vcs_sha1=30002b4228f7cdee309217b6bf6eee099dda0b00 dirty=None checked_out=30002b4228f7cdee309217b6bf6eee099dda0b00 used_tag=None path_in_vcs=. rust_version=None
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
