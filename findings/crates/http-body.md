# crates.io divergence: http-body 1.1.0

- package: http-body
- version: 1.1.0
- source_ref: https://github.com/hyperium/http-body@2fb78de9c875c364b7eb1a1a117acc3b83ffb13a
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: source_ref_mismatch
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin 2fb78de9c875c364b7eb1a1a117acc3b83ffb13a && git checkout FETCH_HEAD; cd http-body; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/http-body-1.1.0.crate
- diff_summary: published ca2a8f2913ee65f60facd6a5905613afaa448497a0230cc41ce022d93290bc2c vs rebuilt na; changed=0 missing=0 extra=0; order_same=None
- evidence: vcs_sha1=2fb78de9c875c364b7eb1a1a117acc3b83ffb13a dirty=True checked_out=2fb78de9c875c364b7eb1a1a117acc3b83ffb13a used_tag=None path_in_vcs=http-body rust_version=1.61
- note: .cargo_vcs_info.json says dirty=true; the recorded sha 2fb78de9 checks out source whose Cargo.toml is version 1.0.1, but the registry published 1.1.0. The published source is NOT at the recorded commit.
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
