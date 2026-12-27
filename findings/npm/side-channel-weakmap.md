# npm side-channel-weakmap@1.0.2

- package: side-channel-weakmap
- version: 1.0.2
- source_ref: ca1790715cf6f3cb35a4acd4fd0731790f9814b3
- repository: git+https://github.com/ljharb/side-channel-weakmap.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: source_has_extra_files
- oss_rebuild_attestation: no-attestation
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/ljharb/side-channel-weakmap.git; git checkout ca1790715cf6f3cb35a4acd4fd0731790f9814b3; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=0, files_only_rebuilt=6, same-path changed=0.
- evidence: published_sha256=3b2a54f0c5e7ad898c8f0ffda2a6805fb2cc5d68f53addf0b4a9ec0db9d0d06e; rebuilt_sha256=dcb12556b190c8066ec6b32712ae5f900ece1c9ff753866e22cd926488ba526a; files_only_published=0; files_only_rebuilt=6; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/side-channel-weakmap/-/side-channel-weakmap-1.0.2.tgz -o pub.tgz; sha256sum pub.tgz  # expect 3b2a54f0c5e7ad898c8f0ffda2a6805fb2cc5d68f53addf0b4a9ec0db9d0d06e
