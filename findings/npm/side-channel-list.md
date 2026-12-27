# npm side-channel-list@1.0.1

- package: side-channel-list
- version: 1.0.1
- source_ref: 0d8f74e4b2ee518b682cbf859b3ec7b8a6ec48f0
- repository: git+https://github.com/ljharb/side-channel-list.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: source_has_extra_files
- oss_rebuild_attestation: no-attestation
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/ljharb/side-channel-list.git; git checkout 0d8f74e4b2ee518b682cbf859b3ec7b8a6ec48f0; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=0, files_only_rebuilt=6, same-path changed=0.
- evidence: published_sha256=793c94ac215be772757045f8804406578b8cbc1bda7e1cde23011f9145af74f7; rebuilt_sha256=b2dee319a60ab166e46dbb15702ee26080e34070888cb9baba1570c19b20aa50; files_only_published=0; files_only_rebuilt=6; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/side-channel-list/-/side-channel-list-1.0.1.tgz -o pub.tgz; sha256sum pub.tgz  # expect 793c94ac215be772757045f8804406578b8cbc1bda7e1cde23011f9145af74f7
