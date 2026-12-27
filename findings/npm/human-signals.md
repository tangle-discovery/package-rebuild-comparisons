# npm human-signals@8.0.1

- package: human-signals
- version: 8.0.1
- source_ref: 3eee85df2ca85d49dd26e37351c6913219a8fa31
- repository: git+https://github.com/ehmicky/human-signals.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: published_has_extra_files
- oss_rebuild_attestation: no-attestation
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/ehmicky/human-signals.git; git checkout 3eee85df2ca85d49dd26e37351c6913219a8fa31; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=5, files_only_rebuilt=0, same-path changed=0.
- evidence: published_sha256=b2397ed9013d69c3de60256cb3a55c5a651b9c860caf8470a17e70eb7129d4f6; rebuilt_sha256=603a0a9f85cca3b330185afd3c3b9717ea47d95e5c6184350a60ced332fdc8fa; files_only_published=5; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/human-signals/-/human-signals-8.0.1.tgz -o pub.tgz; sha256sum pub.tgz  # expect b2397ed9013d69c3de60256cb3a55c5a651b9c860caf8470a17e70eb7129d4f6
