# npm parse-json@8.3.0

- package: parse-json
- version: 8.3.0
- source_ref: 6fee59751db59a539fdf53537101a1d7c6378a65
- repository: git+https://github.com/sindresorhus/parse-json.git
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- oss_rebuild_attestation: attested:20
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/sindresorhus/parse-json.git; git checkout 6fee59751db59a539fdf53537101a1d7c6378a65; npm pack --ignore-scripts`
- diff_summary: Extracted file trees identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS and tar metadata), so the tarball sha256 differs.
- evidence: published_sha256=417c68fbbfb5a7ebb279f1972de2c1253e7de2979b1a7ded32e1063d3b47d148; rebuilt_sha256=b34ec0b25f673325b7c6ee156b12ba45e26fa1858ed32b94bc2cfe293a1113e5; files_only_published=0; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/parse-json/-/parse-json-8.3.0.tgz -o pub.tgz; sha256sum pub.tgz  # expect 417c68fbbfb5a7ebb279f1972de2c1253e7de2979b1a7ded32e1063d3b47d148
