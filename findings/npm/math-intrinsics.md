# npm math-intrinsics@1.1.0

- package: math-intrinsics
- version: 1.1.0
- source_ref: 84ffc824e044a91da1b847bde30c0286519eabf1
- repository: git+https://github.com/es-shims/math-intrinsics.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: source_has_extra_files
- oss_rebuild_attestation: no-attestation
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/es-shims/math-intrinsics.git; git checkout 84ffc824e044a91da1b847bde30c0286519eabf1; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=0, files_only_rebuilt=6, same-path changed=0.
- evidence: published_sha256=b8c2c35575493dc086df88cfc468a9e2651b6617336480ab3f00fcf853f443a7; rebuilt_sha256=76ca66c8f83f7c40eb844512653771b9e51b29d36e325267017f278fb7e272d7; files_only_published=0; files_only_rebuilt=6; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/math-intrinsics/-/math-intrinsics-1.1.0.tgz -o pub.tgz; sha256sum pub.tgz  # expect b8c2c35575493dc086df88cfc468a9e2651b6617336480ab3f00fcf853f443a7
