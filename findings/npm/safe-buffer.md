# npm safe-buffer@5.2.1

- package: safe-buffer
- version: 5.2.1
- source_ref: 89d3d5b4abd6308c6008499520373d204ada694b
- repository: git://github.com/feross/safe-buffer.git
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- oss_rebuild_attestation: attested:11
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git://github.com/feross/safe-buffer.git; git checkout 89d3d5b4abd6308c6008499520373d204ada694b; npm pack --ignore-scripts`
- diff_summary: Extracted file trees identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS and tar metadata), so the tarball sha256 differs.
- evidence: published_sha256=5d181804516c4a693a384272a7bd0e42d17e0d4b301ccfbe408669ccafdcb3e8; rebuilt_sha256=41a1bc962e5ff748eb0e633a46b20e8c9e74cd33a452642db8fad7185ac4cd55; files_only_published=0; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/safe-buffer/-/safe-buffer-5.2.1.tgz -o pub.tgz; sha256sum pub.tgz  # expect 5d181804516c4a693a384272a7bd0e42d17e0d4b301ccfbe408669ccafdcb3e8
