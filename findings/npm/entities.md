# npm entities@9.0.0

- package: entities
- version: 9.0.0
- source_ref: a007e7256d47924f43389e3eaf66d2825f6773ef
- repository: git+https://github.com/fb55/entities.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: published_has_extra_files
- oss_rebuild_attestation: attested:27
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/fb55/entities.git; git checkout a007e7256d47924f43389e3eaf66d2825f6773ef; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=32, files_only_rebuilt=0, same-path changed=0.
- evidence: published_sha256=f93f36ae30dbc07243b5ca8e060dee3713fc60968a9475715606c54fa48b48d9; rebuilt_sha256=4beef21e66f36e917886feeaa378f1fdd1e37f2eb042145fbe0c106a63e23c79; files_only_published=32; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/entities/-/entities-9.0.0.tgz -o pub.tgz; sha256sum pub.tgz  # expect f93f36ae30dbc07243b5ca8e060dee3713fc60968a9475715606c54fa48b48d9
