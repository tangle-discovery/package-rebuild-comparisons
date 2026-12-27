# crates.io divergence: version_check 0.9.5

- package: version_check
- version: 0.9.5
- source_ref: https://github.com/SergioBenitez/version_check@d77ef9f27cc336719b2d839d09ee6635dd22f758
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: toolchain_version
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin d77ef9f27cc336719b2d839d09ee6635dd22f758 && git checkout FETCH_HEAD; cd .; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/version_check-0.9.5.crate
- diff_summary: published 0b928f33d975fc6ad9f86c8f283853ad26bdd5b10b7f1542aa2fa15e2289105a vs rebuilt 4851185f0f662fa36a0b025b5e02190b763030cf87a24a3d4782723c3f443ad4; changed=1 missing=0 extra=1; order_same=False
- changed_files: version_check-0.9.5/Cargo.toml(1049B vs 1065B)
- extra_in_rebuild: version_check-0.9.5/Cargo.lock
- evidence: vcs_sha1=d77ef9f27cc336719b2d839d09ee6635dd22f758 dirty=None checked_out=d77ef9f27cc336719b2d839d09ee6635dd22f758 used_tag=None path_in_vcs=. rust_version=None
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
