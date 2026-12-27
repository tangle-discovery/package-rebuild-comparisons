# npm uuid@14.0.3

- package: uuid
- version: 14.0.3
- source_ref: 993ff7b64a289ef7f921ccafc8bb98ef9461d214
- repository: git+https://github.com/uuidjs/uuid.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: published_has_extra_files
- oss_rebuild_attestation: attested:2
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/uuidjs/uuid.git; git checkout 993ff7b64a289ef7f921ccafc8bb98ef9461d214; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=67, files_only_rebuilt=0, same-path changed=0.
- evidence: published_sha256=4750af69abb91dae4c49e4c71c96fd6a3bd0613900f18429b955ad6fb8099977; rebuilt_sha256=a715db640fc1d8f517e1d76c9bf722661397ec5d332c05b4fc68dc65b249b941; files_only_published=67; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/uuid/-/uuid-14.0.3.tgz -o pub.tgz; sha256sum pub.tgz  # expect 4750af69abb91dae4c49e4c71c96fd6a3bd0613900f18429b955ad6fb8099977
