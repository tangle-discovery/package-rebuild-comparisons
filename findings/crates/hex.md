# crates.io divergence: hex 0.4.3

- package: hex
- version: 0.4.3
- source_ref: https://github.com/KokaKiwi/rust-hex@b2b4370b5bf021b98ee7adc92233e8de3f2de792
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: toolchain_version
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin b2b4370b5bf021b98ee7adc92233e8de3f2de792 && git checkout FETCH_HEAD; cd .; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/hex-0.4.3.crate
- diff_summary: published 7f24254aa9a54b5c858eaee2f5bccdb46aaf0e486a595ed5fd8f86ba55232a70 vs rebuilt fc6aa62fd22217168ee003ad3601f293e381df454bc7999cb4b51d1aa177780b; changed=2 missing=0 extra=1; order_same=False
- changed_files: hex-0.4.3/.cargo_vcs_info.json(74B vs 94B); hex-0.4.3/Cargo.toml(1578B vs 1843B)
- extra_in_rebuild: hex-0.4.3/Cargo.lock
- evidence: vcs_sha1=b2b4370b5bf021b98ee7adc92233e8de3f2de792 dirty=None checked_out=b2b4370b5bf021b98ee7adc92233e8de3f2de792 used_tag=None path_in_vcs=. rust_version=None
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
