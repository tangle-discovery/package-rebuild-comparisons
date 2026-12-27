# npm nanoid@6.0.2

- package: nanoid
- version: 6.0.2
- source_ref: 3167e108865702c0539d8e552365ed840ac9d8d9
- repository: git+https://github.com/ai/nanoid.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: artifact_built_not_in_source
- oss_rebuild_attestation: no-attestation
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/ai/nanoid.git; git checkout 3167e108865702c0539d8e552365ed840ac9d8d9; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=0, files_only_rebuilt=18, same-path changed=6. Changed: ./README.md, ./index.browser.js, ./index.js, ./non-secure/index.js, ./package.json, ./url-alphabet/index.js
- evidence: published_sha256=91f1fbef0fc30de371dbf9dfe668942b317503477d267920c5a9ea9b994be569; rebuilt_sha256=2df8990b094aa61b2cfd8a7ab8942c9edaf85de337e508a5e47279d2dbd1e14f; files_only_published=0; files_only_rebuilt=18; files_changed=6
- recheck_hint: curl -sSL https://registry.npmjs.org/nanoid/-/nanoid-6.0.2.tgz -o pub.tgz; sha256sum pub.tgz  # expect 91f1fbef0fc30de371dbf9dfe668942b317503477d267920c5a9ea9b994be569
