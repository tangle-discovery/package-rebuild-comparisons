# npm bytes@3.1.2

- package: bytes
- version: 3.1.2
- source_ref: 9ddc13b6c66e0cb293616fba246e05db4b6cef4d
- repository: git+https://github.com/visionmedia/bytes.js.git
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- oss_rebuild_attestation: attested:12
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/visionmedia/bytes.js.git; git checkout 9ddc13b6c66e0cb293616fba246e05db4b6cef4d; npm pack --ignore-scripts`
- diff_summary: Extracted file trees identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS and tar metadata), so the tarball sha256 differs.
- evidence: published_sha256=835e37ad5a40da45eaed6e32d99847627a15b2a4671741182521fe48dee3c581; rebuilt_sha256=e4dd3e76a487f29c2305b96c7ce0840e89a5a3337c4efffd5c247e99c2ceedfb; files_only_published=0; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/bytes/-/bytes-3.1.2.tgz -o pub.tgz; sha256sum pub.tgz  # expect 835e37ad5a40da45eaed6e32d99847627a15b2a4671741182521fe48dee3c581
