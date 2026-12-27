# crates.io divergence: memoffset 0.9.1

- package: memoffset
- version: 0.9.1
- source_ref: https://github.com/Gilnaa/memoffset@153fc3d50f03755be53148bc3eb97390f9011e45
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: toolchain_version
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin 153fc3d50f03755be53148bc3eb97390f9011e45 && git checkout FETCH_HEAD; cd .; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/memoffset-0.9.1.crate
- diff_summary: published 488016bfae457b036d996092f6cb448677611ce4449e970ceaf42695203f218a vs rebuilt 49b915db5984c02a546fd11ffca4fdcc77383bb3385248ad1bc9592506852c77; changed=1 missing=0 extra=1; order_same=False
- changed_files: memoffset-0.9.1/Cargo.toml(970B vs 1127B)
- extra_in_rebuild: memoffset-0.9.1/Cargo.lock
- evidence: vcs_sha1=153fc3d50f03755be53148bc3eb97390f9011e45 dirty=None checked_out=153fc3d50f03755be53148bc3eb97390f9011e45 used_tag=None path_in_vcs=. rust_version=None
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
