# crates.io divergence: ring 0.17.14

- package: ring
- version: 0.17.14
- source_ref: https://github.com/briansmith/ring@2723abbca9e83347d82b056d5b239c6604f786df
- packer_tool: cargo 1.99.1
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: packaging_metadata_missing_generated
- one_command_rebuild: git init && git remote add origin <repo> && git fetch --depth 1 origin 2723abbca9e83347d82b056d5b239c6604f786df && git checkout FETCH_HEAD; cd .; CARGO_TARGET_DIR=$(mktemp -d) cargo package --no-verify --allow-dirty; sha256sum $CARGO_TARGET_DIR/package/ring-0.17.14.crate
- diff_summary: published a4689e6c2294d81e88dc6261c768b63bc4fcdb852be6d1352498b114f61383b7 vs rebuilt ab2aec3302127552beebd34735badc6de38ac17b1c52d6931871adb5e7cf08ec; changed=2 missing=106 extra=0; order_same=False
- changed_files: ring-0.17.14/.cargo_vcs_info.json(113B vs 94B); ring-0.17.14/Cargo.lock(9589B vs 13501B)
- missing_in_rebuild: ring-0.17.14/pregenerated/aes-gcm-avx2-x86_64-elf.S, ring-0.17.14/pregenerated/aes-gcm-avx2-x86_64-macosx.S, ring-0.17.14/pregenerated/aes-gcm-avx2-x86_64-nasm.asm, ring-0.17.14/pregenerated/aes-gcm-avx2-x86_64-nasm.o, ring-0.17.14/pregenerated/aesni-gcm-x86_64-elf.S, ring-0.17.14/pregenerated/aesni-gcm-x86_64-macosx.S, ring-0.17.14/pregenerated/aesni-gcm-x86_64-nasm.asm, ring-0.17.14/pregenerated/aesni-gcm-x86_64-nasm.o, ring-0.17.14/pregenerated/aesni-x86-elf.S, ring-0.17.14/pregenerated/aesni-x86-win32n.asm ...
- evidence: vcs_sha1=2723abbca9e83347d82b056d5b239c6604f786df dirty=True checked_out=2723abbca9e83347d82b056d5b239c6604f786df used_tag=None path_in_vcs=. rust_version=1.66.0
- recheck_hint: re-run the one-command rebuild from a clean clone at the recorded sha; compare sha256sum of the produced .crate to the published checksum.
