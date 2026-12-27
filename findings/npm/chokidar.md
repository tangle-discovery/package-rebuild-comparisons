# npm chokidar@6.0.1

- package: chokidar
- version: 6.0.1
- source_ref: 21f5a565bf7311bc6b1ab094c968ebceecc6f94b
- repository: git+https://github.com/paulmillr/chokidar.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: published_has_extra_files
- oss_rebuild_attestation: attested:62
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/paulmillr/chokidar.git; git checkout 21f5a565bf7311bc6b1ab094c968ebceecc6f94b; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=12, files_only_rebuilt=0, same-path changed=0.
- evidence: published_sha256=e5429e7b0c5ad06310a90c38b23ae88951ee0a001628cffbf53bc2e163b5c8ee; rebuilt_sha256=78b287df1cf723d3d9e8790621ece2eeebe62cd999d7b2b542e3d4814eec0fa2; files_only_published=12; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/chokidar/-/chokidar-6.0.1.tgz -o pub.tgz; sha256sum pub.tgz  # expect e5429e7b0c5ad06310a90c38b23ae88951ee0a001628cffbf53bc2e163b5c8ee
