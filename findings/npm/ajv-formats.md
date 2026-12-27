# npm ajv-formats@3.0.1

- package: ajv-formats
- version: 3.0.1
- source_ref: 1fb3fa7d967f919ff924bb34aef73a2f39ab0de3
- repository: git+https://github.com/ajv-validator/ajv-formats.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: published_has_extra_files
- oss_rebuild_attestation: attested:19
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/ajv-validator/ajv-formats.git; git checkout 1fb3fa7d967f919ff924bb34aef73a2f39ab0de3; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=9, files_only_rebuilt=0, same-path changed=0.
- evidence: published_sha256=f4d6980fd367381fd29199066911e863db8d97496613b6c2c5b91563a150acc5; rebuilt_sha256=9f6e0ff74adb48183d90593a11886ec4c428119014e0af04189e57369482ac5f; files_only_published=9; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/ajv-formats/-/ajv-formats-3.0.1.tgz -o pub.tgz; sha256sum pub.tgz  # expect f4d6980fd367381fd29199066911e863db8d97496613b6c2c5b91563a150acc5
