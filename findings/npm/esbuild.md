# npm esbuild@0.28.2

- package: esbuild
- version: 0.28.2
- source_ref: 609683d892977362a0f99026cb74b96263d728a9
- repository: git+https://github.com/evanw/esbuild.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: published_has_extra_files
- oss_rebuild_attestation: no-attestation
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/evanw/esbuild.git; git checkout 609683d892977362a0f99026cb74b96263d728a9; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=4, files_only_rebuilt=0, same-path changed=0.
- evidence: published_sha256=e045f94c235c7adc50e77ba2a579c7bec41b496b6b47c3a7845f7c1e19959a88; rebuilt_sha256=2ced9970f367095b1fa89a1479818028f93b33d98f3619ce099c1c0a81ae07bd; files_only_published=4; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/esbuild/-/esbuild-0.28.2.tgz -o pub.tgz; sha256sum pub.tgz  # expect e045f94c235c7adc50e77ba2a579c7bec41b496b6b47c3a7845f7c1e19959a88
