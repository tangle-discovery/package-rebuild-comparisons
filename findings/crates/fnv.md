# crates.io divergence: fnv 1.0.7

- package: fnv
- version: 1.0.7
- source_ref: https://github.com/servo/rust-fnv@4b4784ebfd3332dc61f0640764d6f1140e03a9ab
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: toolchain_version
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin 4b4784ebfd3332dc61f0640764d6f1140e03a9ab && git checkout FETCH_HEAD; cd .; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/fnv-1.0.7.crate
- diff_summary: published 3f9eec918d3f24069decb9af1554cad7c880e2da24a9afd88aca000531ab82c1 vs rebuilt 6b9066331fee4091cb25d815b3f6d3e02faeb4733b0d1c904f338ab261addf84; changed=2 missing=0 extra=1; order_same=False
- changed_files: fnv-1.0.7/.cargo_vcs_info.json(74B vs 94B); fnv-1.0.7/Cargo.toml(886B vs 934B)
- extra_in_rebuild: fnv-1.0.7/Cargo.lock
- evidence: vcs_sha1=4b4784ebfd3332dc61f0640764d6f1140e03a9ab dirty=None checked_out=4b4784ebfd3332dc61f0640764d6f1140e03a9ab used_tag=None path_in_vcs=. rust_version=None
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
