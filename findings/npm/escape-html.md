# npm escape-html@1.0.3

- package: escape-html
- version: 1.0.3
- source_ref: 7ac2ea3977fcac3d4c5be8d2a037812820c65f28
- repository: https://github.com/component/escape-html
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- oss_rebuild_attestation: attested:3
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone https://github.com/component/escape-html; git checkout 7ac2ea3977fcac3d4c5be8d2a037812820c65f28; npm pack --ignore-scripts`
- diff_summary: Extracted file trees identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS and tar metadata), so the tarball sha256 differs.
- evidence: published_sha256=a101155c3cbdfb1e4f98f2f83c8b5e392db6accfa606df0eba8b87a5762b0366; rebuilt_sha256=2db8de6d863a724f471e43ea3aec3fad9a2e1a798fa8bd70b299e4821654c60a; files_only_published=0; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/escape-html/-/escape-html-1.0.3.tgz -o pub.tgz; sha256sum pub.tgz  # expect a101155c3cbdfb1e4f98f2f83c8b5e392db6accfa606df0eba8b87a5762b0366
