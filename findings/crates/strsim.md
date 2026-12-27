# crates.io divergence: strsim 0.11.1

- package: strsim
- version: 0.11.1
- source_ref: https://github.com/rapidfuzz/strsim-rs@76c5a900e6e12cfc605eee5ab6e36300384c8682
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: toolchain_version
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin 76c5a900e6e12cfc605eee5ab6e36300384c8682 && git checkout FETCH_HEAD; cd .; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/strsim-0.11.1.crate
- diff_summary: published 7da8b5736845d9f2fcb837ea5d9e2628564b3b043a70948a3f0b778838c5fb4f vs rebuilt edfb2037a8b77001c61d2d71384807ebc71c291afef2d4f2273e2937716c16da; changed=1 missing=0 extra=1; order_same=False
- changed_files: strsim-0.11.1/Cargo.toml(1144B vs 1394B)
- extra_in_rebuild: strsim-0.11.1/Cargo.lock
- evidence: vcs_sha1=76c5a900e6e12cfc605eee5ab6e36300384c8682 dirty=None checked_out=76c5a900e6e12cfc605eee5ab6e36300384c8682 used_tag=None path_in_vcs=. rust_version=1.56
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
