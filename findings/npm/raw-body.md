# npm raw-body@4.0.0

- package: raw-body
- version: 4.0.0
- source_ref: c3949f885af40733c680eb410b7d1f5aeddc2877
- repository: git+https://github.com/stream-utils/raw-body.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: published_has_extra_files
- oss_rebuild_attestation: attested:20
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/stream-utils/raw-body.git; git checkout c3949f885af40733c680eb410b7d1f5aeddc2877; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=2, files_only_rebuilt=0, same-path changed=0.
- evidence: published_sha256=b7a0678ec991590aad00997d38533219e86e974642fd2af1d16192fcac6ed257; rebuilt_sha256=f288869d0a13c9d7609397490336b551be01cf970be9ee3408542ccdd4a13e77; files_only_published=2; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/raw-body/-/raw-body-4.0.0.tgz -o pub.tgz; sha256sum pub.tgz  # expect b7a0678ec991590aad00997d38533219e86e974642fd2af1d16192fcac6ed257
