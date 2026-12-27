# crates.io divergence: subtle 2.6.1

- package: subtle
- version: 2.6.1
- source_ref: https://github.com/dalek-cryptography/subtle@5457b5448b021d1da101ababbb854e6657233943
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: toolchain_version
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin 5457b5448b021d1da101ababbb854e6657233943 && git checkout FETCH_HEAD; cd .; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/subtle-2.6.1.crate
- diff_summary: published 13c2bddecc57b384dee18652358fb23172facb8a2c51ccc10d74c157bdea3292 vs rebuilt e3085f1212542d9c2e7ba5929a7ad49aed2a78fdfa011b2334e7d47f687f20e3; changed=1 missing=0 extra=1; order_same=False
- changed_files: subtle-2.6.1/Cargo.toml(1532B vs 1548B)
- extra_in_rebuild: subtle-2.6.1/Cargo.lock
- evidence: vcs_sha1=5457b5448b021d1da101ababbb854e6657233943 dirty=None checked_out=5457b5448b021d1da101ababbb854e6657233943 used_tag=None path_in_vcs=. rust_version=None
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
