# npm get-caller-file@2.0.5

- package: get-caller-file
- version: 2.0.5
- source_ref: 2383bf9e98ed3c568ff69d7586cf59c0f1dcb9d3
- repository: git+https://github.com/stefanpenner/get-caller-file.git
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- oss_rebuild_attestation: attested:10
- method: declared build path (install + build + pack)
- one_command_rebuild: `git clone git+https://github.com/stefanpenner/get-caller-file.git; git checkout 2383bf9e98ed3c568ff69d7586cf59c0f1dcb9d3; npm pack --ignore-scripts`
- diff_summary: Extracted file trees identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS and tar metadata), so the tarball sha256 differs.
- evidence: published_sha256=7b13e1c81949ff4c1baae4ac4e34990492d5e8a86dab7e3b90027b1f5126935f; rebuilt_sha256=a124f60a9cbac5f40eaa68fbe41a1ccb11a084fd9ce189fe557e33bb2cdf1268; files_only_published=0; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/get-caller-file/-/get-caller-file-2.0.5.tgz -o pub.tgz; sha256sum pub.tgz  # expect 7b13e1c81949ff4c1baae4ac4e34990492d5e8a86dab7e3b90027b1f5126935f
