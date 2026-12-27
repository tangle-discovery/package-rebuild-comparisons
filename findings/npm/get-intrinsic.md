# npm get-intrinsic@1.3.0

- package: get-intrinsic
- version: 1.3.0
- source_ref: 9d747e0540e5e03421e7411b7946c23f4b010fd5
- repository: git+https://github.com/ljharb/get-intrinsic.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: source_has_extra_files
- oss_rebuild_attestation: attested:17
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/ljharb/get-intrinsic.git; git checkout 9d747e0540e5e03421e7411b7946c23f4b010fd5; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=0, files_only_rebuilt=6, same-path changed=0.
- evidence: published_sha256=662e27e54e00fe46fbb08f9f4aacb054e3695dbe72cc14b436613fbcfb780544; rebuilt_sha256=433591904c61fd25af59a46d435dee5deb7d0a9754d0df57d974c5fb2dc88c6d; files_only_published=0; files_only_rebuilt=6; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/get-intrinsic/-/get-intrinsic-1.3.0.tgz -o pub.tgz; sha256sum pub.tgz  # expect 662e27e54e00fe46fbb08f9f4aacb054e3695dbe72cc14b436613fbcfb780544
