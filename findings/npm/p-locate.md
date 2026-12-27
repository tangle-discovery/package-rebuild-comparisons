# npm p-locate@7.0.0

- package: p-locate
- version: 7.0.0
- source_ref: b9ccdaaa83f8d2f53f8acf8ff3c97b7aa21f655b
- repository: git+https://github.com/sindresorhus/p-locate.git
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- oss_rebuild_attestation: attested:8
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/sindresorhus/p-locate.git; git checkout b9ccdaaa83f8d2f53f8acf8ff3c97b7aa21f655b; npm pack --ignore-scripts`
- diff_summary: Extracted file trees identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS and tar metadata), so the tarball sha256 differs.
- evidence: published_sha256=8d4fc621993ee46e8324d2c6c6b2a7ce7a741663820ee80d6b82c082e4680f0a; rebuilt_sha256=cdd336984ba50d94f72d087360fe6e7e9e70d17f4309869cf214b1373934afd9; files_only_published=0; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/p-locate/-/p-locate-7.0.0.tgz -o pub.tgz; sha256sum pub.tgz  # expect 8d4fc621993ee46e8324d2c6c6b2a7ce7a741663820ee80d6b82c082e4680f0a
