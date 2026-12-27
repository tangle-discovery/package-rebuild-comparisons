# npm react-dom@19.3.1

- package: react-dom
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
- diff_summary: File tree differs: files_only_published=28, files_only_rebuilt=2, same-path changed=14. Changed: ./client.js, ./index.js, ./package.json, ./profiling.js, ./server.browser.js, ./server.bun.js ...
- evidence: published_sha256=8b49975821eec6311e00d2b3f4b8337923253c876517388a33f9839c61ab262e; rebuilt_sha256=989051c4c132b883e8f987a78c00f09adaf3031f94577d8b4ba8a1147dcbb9a4; files_only_published=28; files_only_rebuilt=2; files_changed=14
- recheck_hint: curl -sSL https://registry.npmjs.org/react-dom/-/react-dom-19.3.1.tgz -o pub.tgz; sha256sum pub.tgz  # expect 8b49975821eec6311e00d2b3f4b8337923253c876517388a33f9839c61ab262e
