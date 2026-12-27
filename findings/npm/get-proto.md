# npm get-proto@1.0.1

- package: get-proto
- version: 1.0.1
- source_ref: 1b92a72e80c026d391589a807272c50469d37c43
- repository: git+https://github.com/ljharb/get-proto.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: source_has_extra_files
- oss_rebuild_attestation: no-attestation
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/ljharb/get-proto.git; git checkout 1b92a72e80c026d391589a807272c50469d37c43; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=0, files_only_rebuilt=6, same-path changed=0.
- evidence: published_sha256=eb2cc52afb1f1fd82c5fc2a58c2380f0f16fdcdb5631538f3c66887435d70681; rebuilt_sha256=617396f9e39a3c08780d70d30cb2e2c4e8c9114ebcf7f38987373002151794b8; files_only_published=0; files_only_rebuilt=6; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/get-proto/-/get-proto-1.0.1.tgz -o pub.tgz; sha256sum pub.tgz  # expect eb2cc52afb1f1fd82c5fc2a58c2380f0f16fdcdb5631538f3c66887435d70681
