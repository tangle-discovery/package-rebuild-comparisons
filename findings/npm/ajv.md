# npm ajv@8.20.0

- package: ajv
- version: 8.20.0
- source_ref: 0fba0b8e649909613cfce0999b149cd08f4a4987
- repository: git+https://github.com/ajv-validator/ajv.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: published_has_extra_files
- oss_rebuild_attestation: attested:8
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/ajv-validator/ajv.git; git checkout 0fba0b8e649909613cfce0999b149cd08f4a4987; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=337, files_only_rebuilt=0, same-path changed=0.
- evidence: published_sha256=b2f0b3a893bbb8cc5efb6814f08b1499e19e31d5dd73683f5893382f48f6e7b3; rebuilt_sha256=938804dc707871c32a8c6a78e5a591bd62fe0bd0c7609071a9528b962e1e3e76; files_only_published=337; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/ajv/-/ajv-8.20.0.tgz -o pub.tgz; sha256sum pub.tgz  # expect b2f0b3a893bbb8cc5efb6814f08b1499e19e31d5dd73683f5893382f48f6e7b3
