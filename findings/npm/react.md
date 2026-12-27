# npm react@19.3.1

- package: react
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
- diff_summary: File tree differs: files_only_published=18, files_only_rebuilt=0, same-path changed=8. Changed: ./compiler-runtime.js, ./index.js, ./jsx-dev-runtime.js, ./jsx-dev-runtime.react-server.js, ./jsx-runtime.js, ./jsx-runtime.react-server.js ...
- evidence: published_sha256=56936913918dcf1f7a6fe58784e79df54b18200a88655ce809cf5e9c4ef871aa; rebuilt_sha256=401c771cf319697750c5957f8abcbd1c2e928e977d1a3ecab37de616a2a989e8; files_only_published=18; files_only_rebuilt=0; files_changed=8
- recheck_hint: curl -sSL https://registry.npmjs.org/react/-/react-19.3.1.tgz -o pub.tgz; sha256sum pub.tgz  # expect 56936913918dcf1f7a6fe58784e79df54b18200a88655ce809cf5e9c4ef871aa
