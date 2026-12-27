# npm es-object-atoms@1.1.2

- package: es-object-atoms
- version: 1.1.2
- source_ref: 9e62644a85743af8a51d3e276bc40c3cd4cafcd1
- repository: git+https://github.com/ljharb/es-object-atoms.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: source_has_extra_files
- oss_rebuild_attestation: no-attestation
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/ljharb/es-object-atoms.git; git checkout 9e62644a85743af8a51d3e276bc40c3cd4cafcd1; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=0, files_only_rebuilt=5, same-path changed=0.
- evidence: published_sha256=f295c5df6751c65b4b9492b03c88fab5e13419de28a51ecdf17e693b4a421af0; rebuilt_sha256=c981d60b65dded72f57d653f82fb2c3bea99ed09b37cf067e4f97fe9f570f3b7; files_only_published=0; files_only_rebuilt=5; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/es-object-atoms/-/es-object-atoms-1.1.2.tgz -o pub.tgz; sha256sum pub.tgz  # expect f295c5df6751c65b4b9492b03c88fab5e13419de28a51ecdf17e693b4a421af0
