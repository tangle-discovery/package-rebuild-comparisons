# npm rolldown@1.5.1

- package: rolldown
- version: 1.5.1
- source_ref: v1.5.1(tag)
- repository: git+https://github.com/rolldown/rolldown.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: published_has_extra_files
- oss_rebuild_attestation: no-attestation
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/rolldown/rolldown.git; git checkout v1.5.1(tag); npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=49, files_only_rebuilt=0, same-path changed=1. Changed: ./package.json
- evidence: published_sha256=78cecd868cf3a3c3f7b79082720e5821cc785f70e1081a40236b8bd773639749; rebuilt_sha256=340e548a8ee816769cbd931f6251529e8f50ce4ae23129738e50333ae3038708; files_only_published=49; files_only_rebuilt=0; files_changed=1
- recheck_hint: curl -sSL https://registry.npmjs.org/rolldown/-/rolldown-1.5.1.tgz -o pub.tgz; sha256sum pub.tgz  # expect 78cecd868cf3a3c3f7b79082720e5821cc785f70e1081a40236b8bd773639749
