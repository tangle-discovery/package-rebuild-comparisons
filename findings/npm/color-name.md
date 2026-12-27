# npm color-name@2.1.1

- package: color-name
- version: 2.1.1
- source_ref: ac6cd6f0e4105534fd8da9ce6707dfecd7dd7d93
- repository: git+https://github.com/colorjs/color-name.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: manifest_version_mismatch
- oss_rebuild_attestation: attested:3
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/colorjs/color-name.git; git checkout ac6cd6f0e4105534fd8da9ce6707dfecd7dd7d93; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=0, files_only_rebuilt=0, same-path changed=2. Changed: ./README.md, ./package.json
- evidence: published_sha256=94fd34b8f6b573fd0a4a07f5f029beaf2c8ee9a2b7cd0d47fdd6c95c89b50125; rebuilt_sha256=9549fce8c3d588604cb1f992b201e813ed35919296cbe6fe73cf78a4a49e1471; files_only_published=0; files_only_rebuilt=0; files_changed=2
- recheck_hint: curl -sSL https://registry.npmjs.org/color-name/-/color-name-2.1.1.tgz -o pub.tgz; sha256sum pub.tgz  # expect 94fd34b8f6b573fd0a4a07f5f029beaf2c8ee9a2b7cd0d47fdd6c95c89b50125
