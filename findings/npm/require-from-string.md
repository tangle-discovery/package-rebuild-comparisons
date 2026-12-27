# npm require-from-string@2.0.2

- package: require-from-string
- version: 2.0.2
- source_ref: d1575a49065eb7a49b86b4de963f04f1a14dfd60
- repository: git+https://github.com/floatdrop/require-from-string.git
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- oss_rebuild_attestation: attested:7
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/floatdrop/require-from-string.git; git checkout d1575a49065eb7a49b86b4de963f04f1a14dfd60; npm pack --ignore-scripts`
- diff_summary: Extracted file trees identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS and tar metadata), so the tarball sha256 differs.
- evidence: published_sha256=cb694a4965908f7775a0c757f00cf4e624d193cd71d77988fbcca0f597b88d82; rebuilt_sha256=e44931ac0b86a37293a8d796ea8b84350475b385f6066ce13640aa0eb1375b93; files_only_published=0; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/require-from-string/-/require-from-string-2.0.2.tgz -o pub.tgz; sha256sum pub.tgz  # expect cb694a4965908f7775a0c757f00cf4e624d193cd71d77988fbcca0f597b88d82
