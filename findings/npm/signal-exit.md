# npm signal-exit@4.1.0

- package: signal-exit
- version: 4.1.0
- source_ref: 458776d9cf8be89712aa1f7b45bb2163ce15ef4a
- repository: git+https://github.com/tapjs/signal-exit.git
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- oss_rebuild_attestation: attested:17
- method: declared build path (install + build + pack)
- one_command_rebuild: `git clone git+https://github.com/tapjs/signal-exit.git; git checkout 458776d9cf8be89712aa1f7b45bb2163ce15ef4a; npm pack --ignore-scripts`
- diff_summary: Extracted file trees identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS and tar metadata), so the tarball sha256 differs.
- evidence: published_sha256=9d3b58a811ecf6a641537387289274cd14f5bb912a27e4f1f2a74182bca8b795; rebuilt_sha256=c1396071f4d1dfe13abf9c65638f7bd128e46690b1178f5af476cd9dbae0d732; files_only_published=0; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/signal-exit/-/signal-exit-4.1.0.tgz -o pub.tgz; sha256sum pub.tgz  # expect 9d3b58a811ecf6a641537387289274cd14f5bb912a27e4f1f2a74182bca8b795
