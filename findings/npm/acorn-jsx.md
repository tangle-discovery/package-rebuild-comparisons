# npm acorn-jsx@5.3.2

- package: acorn-jsx
- version: 5.3.2
- source_ref: f5c107b85872230d5016dbb97d71788575cda9c3
- repository: git+https://github.com/acornjs/acorn-jsx.git
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- oss_rebuild_attestation: attested:18
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/acornjs/acorn-jsx.git; git checkout f5c107b85872230d5016dbb97d71788575cda9c3; npm pack --ignore-scripts`
- diff_summary: Extracted file trees identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS and tar metadata), so the tarball sha256 differs.
- evidence: published_sha256=d967b05e40c5396a56d70e0d3150477b969cb6cc1058d68bc2b95ab0159158cc; rebuilt_sha256=8e5fdbf0c3c94aa802261cd0a01c977adc62ddd80a729faa0c1fe7c63736708f; files_only_published=0; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/acorn-jsx/-/acorn-jsx-5.3.2.tgz -o pub.tgz; sha256sum pub.tgz  # expect d967b05e40c5396a56d70e0d3150477b969cb6cc1058d68bc2b95ab0159158cc
