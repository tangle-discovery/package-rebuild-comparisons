# crates.io divergence: untrusted 0.9.0

- package: untrusted
- version: 0.9.0
- source_ref: https://github.com/briansmith/untrusted@89c8b8415f692d3803d183fc5fbf9ec08a6adcf4
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: toolchain_version
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin 89c8b8415f692d3803d183fc5fbf9ec08a6adcf4 && git checkout FETCH_HEAD; cd .; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/untrusted-0.9.0.crate
- diff_summary: published 8ecb6da28b8a351d773b68d5825ac39017e680750f980f3a1a85cd8dd28a47c1 vs rebuilt 844861bd1ea5e2c14bcb902957899df1874a2b1c95267e5fc104176624d47ef9; changed=2 missing=0 extra=1; order_same=False
- changed_files: untrusted-0.9.0/.cargo_vcs_info.json(74B vs 94B); untrusted-0.9.0/Cargo.toml(965B vs 1083B)
- extra_in_rebuild: untrusted-0.9.0/Cargo.lock
- evidence: vcs_sha1=89c8b8415f692d3803d183fc5fbf9ec08a6adcf4 dirty=None checked_out=89c8b8415f692d3803d183fc5fbf9ec08a6adcf4 used_tag=None path_in_vcs=. rust_version=None
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
