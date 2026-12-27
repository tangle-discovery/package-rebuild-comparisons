# npm path-key@4.0.0

- package: path-key
- version: 4.0.0
- source_ref: d5ad08865acad539d2d64655f14987a7ad764451
- repository: git+https://github.com/sindresorhus/path-key.git
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- oss_rebuild_attestation: attested:7
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/sindresorhus/path-key.git; git checkout d5ad08865acad539d2d64655f14987a7ad764451; npm pack --ignore-scripts`
- diff_summary: Extracted file trees identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS and tar metadata), so the tarball sha256 differs.
- evidence: published_sha256=aea29a2c9a0986a2eadb6d872c4e5537995612ea9babcbd8da3c2d74b3f049a7; rebuilt_sha256=51cf8539b534fd90eceff0df7de91cb6e01906bf73d97eeabf2a7e7518222b31; files_only_published=0; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/path-key/-/path-key-4.0.0.tgz -o pub.tgz; sha256sum pub.tgz  # expect aea29a2c9a0986a2eadb6d872c4e5537995612ea9babcbd8da3c2d74b3f049a7
