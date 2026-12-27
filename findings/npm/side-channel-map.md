# npm side-channel-map@1.0.1

- package: side-channel-map
- version: 1.0.1
- source_ref: c14f8ee78a05007b6604d88c6219fe4303e693a3
- repository: git+https://github.com/ljharb/side-channel-map.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: source_has_extra_files
- oss_rebuild_attestation: no-attestation
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/ljharb/side-channel-map.git; git checkout c14f8ee78a05007b6604d88c6219fe4303e693a3; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=0, files_only_rebuilt=6, same-path changed=0.
- evidence: published_sha256=3b256b6421300bcc962d891b1588fd4b64e84e339b9c29f78c61b72f2a7116d6; rebuilt_sha256=af8c1581208108d98f13fe406895b521e582d325a2b15178827f901a22270945; files_only_published=0; files_only_rebuilt=6; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/side-channel-map/-/side-channel-map-1.0.1.tgz -o pub.tgz; sha256sum pub.tgz  # expect 3b256b6421300bcc962d891b1588fd4b64e84e339b9c29f78c61b72f2a7116d6
