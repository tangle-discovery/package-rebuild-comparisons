# npm optionator@0.9.4

- package: optionator
- version: 0.9.4
- source_ref: 4babe25432de186943d78f8f69875d1255802f72
- repository: git://github.com/gkz/optionator.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: published_has_extra_files
- oss_rebuild_attestation: attested:15
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git://github.com/gkz/optionator.git; git checkout 4babe25432de186943d78f8f69875d1255802f72; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=1, files_only_rebuilt=0, same-path changed=0.
- evidence: published_sha256=a772bbe141b4af2c1e65f7530353cd6e978f0349067ea3dc2b0aac2428c2826b; rebuilt_sha256=bf1a38f85c7e56b8803a786f3b7c85d93ba3737964ab9e5db0342bb28fd8609e; files_only_published=1; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/optionator/-/optionator-0.9.4.tgz -o pub.tgz; sha256sum pub.tgz  # expect a772bbe141b4af2c1e65f7530353cd6e978f0349067ea3dc2b0aac2428c2826b
