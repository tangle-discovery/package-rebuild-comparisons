# npm is-plain-obj@4.1.0

- package: is-plain-obj
- version: 4.1.0
- source_ref: 68e8cc77bb1bbd0bf7d629d3574b6ca70289b2cc
- repository: git+https://github.com/sindresorhus/is-plain-obj.git
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- oss_rebuild_attestation: attested:7
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/sindresorhus/is-plain-obj.git; git checkout 68e8cc77bb1bbd0bf7d629d3574b6ca70289b2cc; npm pack --ignore-scripts`
- diff_summary: Extracted file trees identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS and tar metadata), so the tarball sha256 differs.
- evidence: published_sha256=c71d874f7ab7cd560329b080ce790f9768dea503337fe2e2719a18e28be621f7; rebuilt_sha256=e8703387b4a44193349609ac562e33a4fe16239f0eac02347ee2c3f44c14bfd4; files_only_published=0; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/is-plain-obj/-/is-plain-obj-4.1.0.tgz -o pub.tgz; sha256sum pub.tgz  # expect c71d874f7ab7cd560329b080ce790f9768dea503337fe2e2719a18e28be621f7
