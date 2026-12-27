# npm react-is@19.3.1

- package: react-is
- version: 19.3.1
- source_ref: 61aa00df822d0eb76d0362eb8b6fdd3527693efe
- repository: git+https://github.com/react/react.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: artifact_built_not_in_source
- oss_rebuild_attestation: no-attestation
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/react/react.git; git checkout 61aa00df822d0eb76d0362eb8b6fdd3527693efe; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=3, files_only_rebuilt=0, same-path changed=2. Changed: ./index.js, ./package.json
- evidence: published_sha256=2702e6e208fe9d1c34c59f4fba851dd664b39b24acaed7784846460a4e52d76f; rebuilt_sha256=e4f2bfe5efd42d35da7f3a83c696e9511c0ecf041d3496d279f475a387dd5ab8; files_only_published=3; files_only_rebuilt=0; files_changed=2
- recheck_hint: curl -sSL https://registry.npmjs.org/react-is/-/react-is-19.3.1.tgz -o pub.tgz; sha256sum pub.tgz  # expect 2702e6e208fe9d1c34c59f4fba851dd664b39b24acaed7784846460a4e52d76f
