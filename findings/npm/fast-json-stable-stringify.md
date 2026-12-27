# npm fast-json-stable-stringify@2.1.0

- package: fast-json-stable-stringify
- version: 2.1.0
- source_ref: b3ab8bdfb91cb182c93475c2c3518d6224672bb4
- repository: git://github.com/epoberezkin/fast-json-stable-stringify.git
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- oss_rebuild_attestation: attested:2
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git://github.com/epoberezkin/fast-json-stable-stringify.git; git checkout b3ab8bdfb91cb182c93475c2c3518d6224672bb4; npm pack --ignore-scripts`
- diff_summary: Extracted file trees identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS and tar metadata), so the tarball sha256 differs.
- evidence: published_sha256=1e2df822c43e0a2b448e5df79bf8e6d3e085c86e30456cd383a2f96215fd1687; rebuilt_sha256=b5af57200c994f5662a0b025e0c19a802784dd7bd354585c91ec338290d309e7; files_only_published=0; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/fast-json-stable-stringify/-/fast-json-stable-stringify-2.1.0.tgz -o pub.tgz; sha256sum pub.tgz  # expect 1e2df822c43e0a2b448e5df79bf8e6d3e085c86e30456cd383a2f96215fd1687
