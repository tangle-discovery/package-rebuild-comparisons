# npm universalify@2.0.1

- package: universalify
- version: 2.0.1
- source_ref: dc17e0e00fb39c8d52e97ce77e494cdadfa8d19c
- repository: git+https://github.com/RyanZim/universalify.git
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- oss_rebuild_attestation: attested:8
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/RyanZim/universalify.git; git checkout dc17e0e00fb39c8d52e97ce77e494cdadfa8d19c; npm pack --ignore-scripts`
- diff_summary: Extracted file trees identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS and tar metadata), so the tarball sha256 differs.
- evidence: published_sha256=7d07313bb61836a12f0ba5485e67673334a3ee955e7aefb3c4b3fc5a1b7b7865; rebuilt_sha256=ba270259fd6c36c322f7d73a89bedcad54fa3560b8fb7ea733dee6e8d1816225; files_only_published=0; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/universalify/-/universalify-2.0.1.tgz -o pub.tgz; sha256sum pub.tgz  # expect 7d07313bb61836a12f0ba5485e67673334a3ee955e7aefb3c4b3fc5a1b7b7865
