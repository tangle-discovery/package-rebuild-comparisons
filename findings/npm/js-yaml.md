# npm js-yaml@5.6.1

- package: js-yaml
- version: 5.6.1
- source_ref: v5.6.1(tag)
- repository: git+https://github.com/nodeca/js-yaml.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: published_has_extra_files
- oss_rebuild_attestation: attested:76
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/nodeca/js-yaml.git; git checkout v5.6.1(tag); npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=9, files_only_rebuilt=0, same-path changed=0.
- evidence: published_sha256=dbf7782ae5a1ad6f2f84da3eb27dfee41c881633f530de9665320919074c60a8; rebuilt_sha256=42382cd8c2d9a66bfec1ca8af76889ec3c0a5e606ccfdf4a8a45d4ec53861acb; files_only_published=9; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/js-yaml/-/js-yaml-5.6.1.tgz -o pub.tgz; sha256sum pub.tgz  # expect dbf7782ae5a1ad6f2f84da3eb27dfee41c881633f530de9665320919074c60a8
