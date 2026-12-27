# npm tslib@2.9.1

- package: tslib
- version: 2.9.1
- source_ref: v2.9.1(tag)
- repository: git+https://github.com/Microsoft/tslib.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: packaging_metadata
- oss_rebuild_attestation: attested:30
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/Microsoft/tslib.git; git checkout v2.9.1(tag); npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=0, files_only_rebuilt=0, same-path changed=1. Changed: ./README.md
- evidence: published_sha256=8092ae46b512c361b086443cc1b6ae94bfe2587b75034663e4b89d24ba40670a; rebuilt_sha256=5938f030ae5b865fcadcacc3e12667d6fa94b653bd00cae3cbf28deaaef27a97; files_only_published=0; files_only_rebuilt=0; files_changed=1
- recheck_hint: curl -sSL https://registry.npmjs.org/tslib/-/tslib-2.9.1.tgz -o pub.tgz; sha256sum pub.tgz  # expect 8092ae46b512c361b086443cc1b6ae94bfe2587b75034663e4b89d24ba40670a
