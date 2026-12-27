# npm fast-glob@3.3.3

- package: fast-glob
- version: 3.3.3
- source_ref: 48687898dd26d4e935a0e5ecf6720e7c5aeac15d
- repository: git+https://github.com/mrmlnc/fast-glob.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: published_has_extra_files
- oss_rebuild_attestation: attested:16
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/mrmlnc/fast-glob.git; git checkout 48687898dd26d4e935a0e5ecf6720e7c5aeac15d; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=52, files_only_rebuilt=0, same-path changed=0.
- evidence: published_sha256=5571ed1750bd1e77a0e4b5fea6e9afb3f2eb390a9576358c9aaacd04d3f60de8; rebuilt_sha256=71f4c5fc948e1b57719bd59ed22847da6b6e277cac323215db3a2fdf96686d0d; files_only_published=52; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/fast-glob/-/fast-glob-3.3.3.tgz -o pub.tgz; sha256sum pub.tgz  # expect 5571ed1750bd1e77a0e4b5fea6e9afb3f2eb390a9576358c9aaacd04d3f60de8
