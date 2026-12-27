# npm postcss@8.5.35

- package: postcss
- version: 8.5.35
- source_ref: 7c6320aa2e0b538be78d7a10e1c0668d167df1b8
- repository: git+https://github.com/postcss/postcss.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: source_has_extra_files
- oss_rebuild_attestation: no-attestation
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/postcss/postcss.git; git checkout 7c6320aa2e0b538be78d7a10e1c0668d167df1b8; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=0, files_only_rebuilt=8, same-path changed=2. Changed: ./README.md, ./package.json
- evidence: published_sha256=88b69910edc43c975539dd1ac66ba77d9210fac92e55024ff1f9ddb796f90ff0; rebuilt_sha256=d8fdc0a491d4b612b180bf04b99e254f9b5206fce767883ddf5277cba87ed58d; files_only_published=0; files_only_rebuilt=8; files_changed=2
- recheck_hint: curl -sSL https://registry.npmjs.org/postcss/-/postcss-8.5.35.tgz -o pub.tgz; sha256sum pub.tgz  # expect 88b69910edc43c975539dd1ac66ba77d9210fac92e55024ff1f9ddb796f90ff0
