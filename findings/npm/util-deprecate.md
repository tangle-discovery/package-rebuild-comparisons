# npm util-deprecate@1.0.2

- package: util-deprecate
- version: 1.0.2
- source_ref: 475fb6857cd23fafff20c1be846c1350abf8e6d4
- repository: git://github.com/TooTallNate/util-deprecate.git
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- oss_rebuild_attestation: attested:3
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git://github.com/TooTallNate/util-deprecate.git; git checkout 475fb6857cd23fafff20c1be846c1350abf8e6d4; npm pack --ignore-scripts`
- diff_summary: Extracted file trees identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS and tar metadata), so the tarball sha256 differs.
- evidence: published_sha256=79a1de983c1b393180c47456d6b73caab278a00ea6e37d5c6675f2dcdec2a3e5; rebuilt_sha256=3db9aadc01d9f985a32523708c78e9544d2f829d5b03d7651908d7497a7b650a; files_only_published=0; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/util-deprecate/-/util-deprecate-1.0.2.tgz -o pub.tgz; sha256sum pub.tgz  # expect 79a1de983c1b393180c47456d6b73caab278a00ea6e37d5c6675f2dcdec2a3e5
