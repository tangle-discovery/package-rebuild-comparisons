# npm side-channel@1.1.1

- package: side-channel
- version: 1.1.1
- source_ref: 3d260956bc92a85f140352bd814dc5c9d31fc65a
- repository: git+https://github.com/ljharb/side-channel.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: source_has_extra_files
- oss_rebuild_attestation: attested:5
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/ljharb/side-channel.git; git checkout 3d260956bc92a85f140352bd814dc5c9d31fc65a; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=0, files_only_rebuilt=6, same-path changed=0.
- evidence: published_sha256=e6edbc8f203901612a3cd938f940ed520333923986d5427b95c87aa1882e7bd5; rebuilt_sha256=74b648aea9638739bff0d72031a91af831dcd2aac4f8f8e07a110b6c9b7cec33; files_only_published=0; files_only_rebuilt=6; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/side-channel/-/side-channel-1.1.1.tgz -o pub.tgz; sha256sum pub.tgz  # expect e6edbc8f203901612a3cd938f940ed520333923986d5427b95c87aa1882e7bd5
