# npm strip-bom@5.0.0

- package: strip-bom
- version: 5.0.0
- source_ref: b80d7bc94e79b4744d92a2dc6328c91d9afe9775
- repository: git+https://github.com/sindresorhus/strip-bom.git
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- oss_rebuild_attestation: attested:7
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/sindresorhus/strip-bom.git; git checkout b80d7bc94e79b4744d92a2dc6328c91d9afe9775; npm pack --ignore-scripts`
- diff_summary: Extracted file trees identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS and tar metadata), so the tarball sha256 differs.
- evidence: published_sha256=2564be0b0df95f034f085530e554e507833146923cbed55e50c15c01d6c3ed2d; rebuilt_sha256=ef7bfcd98ba996e46a6ce88037a9f9875b442e3c36fccdc2e872899bd678459c; files_only_published=0; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/strip-bom/-/strip-bom-5.0.0.tgz -o pub.tgz; sha256sum pub.tgz  # expect 2564be0b0df95f034f085530e554e507833146923cbed55e50c15c01d6c3ed2d
