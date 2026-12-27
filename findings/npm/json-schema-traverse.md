# npm json-schema-traverse@1.0.0

- package: json-schema-traverse
- version: 1.0.0
- source_ref: 6b45983cd76270042cc79527da5c8972f13599ec
- repository: git+https://github.com/epoberezkin/json-schema-traverse.git
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- oss_rebuild_attestation: attested:6
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/epoberezkin/json-schema-traverse.git; git checkout 6b45983cd76270042cc79527da5c8972f13599ec; npm pack --ignore-scripts`
- diff_summary: Extracted file trees identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS and tar metadata), so the tarball sha256 differs.
- evidence: published_sha256=023222622df29fc274bde5d3590e47aa1d4a8e3c1d6e2aba029948ed79799b21; rebuilt_sha256=47eafdfa33602838ad6249f4d7079ffce313b864fe4661d7cfe03b3d23d8992a; files_only_published=0; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/json-schema-traverse/-/json-schema-traverse-1.0.0.tgz -o pub.tgz; sha256sum pub.tgz  # expect 023222622df29fc274bde5d3590e47aa1d4a8e3c1d6e2aba029948ed79799b21
