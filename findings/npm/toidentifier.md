# npm toidentifier@1.0.1

- package: toidentifier
- version: 1.0.1
- source_ref: a885785de8dc9eb3f5dba0c38de034ffdb68223f
- repository: git+https://github.com/component/toidentifier.git
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- oss_rebuild_attestation: attested:2
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/component/toidentifier.git; git checkout a885785de8dc9eb3f5dba0c38de034ffdb68223f; npm pack --ignore-scripts`
- diff_summary: Extracted file trees identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS and tar metadata), so the tarball sha256 differs.
- evidence: published_sha256=186fcc77488de327daf911d362d4e773bab9909f1df2a5f0c20b875205b92e08; rebuilt_sha256=675e2423d9c8531d39bde1a9141189732102b406391a9416b9cf04ffb5f1965d; files_only_published=0; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/toidentifier/-/toidentifier-1.0.1.tgz -o pub.tgz; sha256sum pub.tgz  # expect 186fcc77488de327daf911d362d4e773bab9909f1df2a5f0c20b875205b92e08
