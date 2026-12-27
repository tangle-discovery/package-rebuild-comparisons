# npm pathe@2.0.3

- package: pathe
- version: 2.0.3
- source_ref: v2.0.3(tag)
- repository: git+https://github.com/unjs/pathe.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: published_has_extra_files
- oss_rebuild_attestation: attested:6
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/unjs/pathe.git; git checkout v2.0.3(tag); npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=12, files_only_rebuilt=0, same-path changed=2. Changed: ./README.md, ./package.json
- evidence: published_sha256=6e3b73bc5dbb7f8a108ff5d8459b07da04062e822c662339416525510696df36; rebuilt_sha256=30b7d28b8514555e6f08c07bfab9d96a13dbf6d8fa0cc776958dbe5589fd8c4c; files_only_published=12; files_only_rebuilt=0; files_changed=2
- recheck_hint: curl -sSL https://registry.npmjs.org/pathe/-/pathe-2.0.3.tgz -o pub.tgz; sha256sum pub.tgz  # expect 6e3b73bc5dbb7f8a108ff5d8459b07da04062e822c662339416525510696df36
