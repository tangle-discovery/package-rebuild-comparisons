# npm tailwindcss@4.3.5

- package: tailwindcss
- version: 4.3.5
- source_ref: v4.3.5(tag)
- repository: https://github.com/tailwindlabs/tailwindcss.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: artifact_built_not_in_source
- oss_rebuild_attestation: attested:1
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone https://github.com/tailwindlabs/tailwindcss.git; git checkout v4.3.5(tag); npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=28, files_only_rebuilt=0, same-path changed=2. Changed: ./index.css, ./package.json
- evidence: published_sha256=3e30a765102ecded1dc1bf50d95de93d94ae0807f86cda155bb2aff4945ebb8b; rebuilt_sha256=eec41e3304cd572d9909806eb22bc8be398242f3b7890b3d84a7b581d9f9521f; files_only_published=28; files_only_rebuilt=0; files_changed=2
- recheck_hint: curl -sSL https://registry.npmjs.org/tailwindcss/-/tailwindcss-4.3.5.tgz -o pub.tgz; sha256sum pub.tgz  # expect 3e30a765102ecded1dc1bf50d95de93d94ae0807f86cda155bb2aff4945ebb8b
