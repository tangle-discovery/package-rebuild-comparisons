# npm esquery@1.7.0

- package: esquery
- version: 1.7.0
- source_ref: 444da2c9b1f973555102b0e3a2c62f5d607dc6fe
- repository: git+https://github.com/estools/esquery.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: published_has_extra_files
- oss_rebuild_attestation: attested:15
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/estools/esquery.git; git checkout 444da2c9b1f973555102b0e3a2c62f5d607dc6fe; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=9, files_only_rebuilt=0, same-path changed=0.
- evidence: published_sha256=19136a1e7ef183bc0f9757197de4a9539a380b70b930d1673ab2eb4097ba7aa5; rebuilt_sha256=ee763e8506c67a0f0539a5361b834e4a66ff81f3f65e616a8ae31cde1d6d9eb4; files_only_published=9; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/esquery/-/esquery-1.7.0.tgz -o pub.tgz; sha256sum pub.tgz  # expect 19136a1e7ef183bc0f9757197de4a9539a380b70b930d1673ab2eb4097ba7aa5
