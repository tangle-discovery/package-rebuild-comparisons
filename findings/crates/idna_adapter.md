# crates.io divergence: idna_adapter 1.2.2

- package: idna_adapter
- version: 1.2.2
- source_ref: https://github.com/hsivonen/idna_adapter@1d9782f32c9e29218542b4a9411a82b35ec5c8cb
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin 1d9782f32c9e29218542b4a9411a82b35ec5c8cb && git checkout FETCH_HEAD; cd .; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/idna_adapter-1.2.2.crate
- diff_summary: published cb68373c0d6620ef8105e855e7745e18b0d00d3bdb07fb532e434244cdb9a714 vs rebuilt 5200420ac973dd7b1acd0f4488a2d20bfda606f0efa68c36d2665067dcde8857; changed=0 missing=0 extra=0; order_same=True
- evidence: vcs_sha1=1d9782f32c9e29218542b4a9411a82b35ec5c8cb dirty=None checked_out=1d9782f32c9e29218542b4a9411a82b35ec5c8cb used_tag=None path_in_vcs=. rust_version=1.86
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
