# npm supports-preserve-symlinks-flag@1.0.0

- package: supports-preserve-symlinks-flag
- version: 1.0.0
- source_ref: 1f7cac19c0c298cf40b3f2f3c735477ad579ac61
- repository: git+https://github.com/inspect-js/node-supports-preserve-symlinks-flag.git
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- oss_rebuild_attestation: attested:1
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/inspect-js/node-supports-preserve-symlinks-flag.git; git checkout 1f7cac19c0c298cf40b3f2f3c735477ad579ac61; npm pack --ignore-scripts`
- diff_summary: Extracted file trees identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS and tar metadata), so the tarball sha256 differs.
- evidence: published_sha256=97da1160af5344534182e72502978374d20875d32c6071cd2dae997be604f7f9; rebuilt_sha256=4175e2276039042c09bb6726bae26b4b1e826916e803dd2a88c5072256e2c84a; files_only_published=0; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/supports-preserve-symlinks-flag/-/supports-preserve-symlinks-flag-1.0.0.tgz -o pub.tgz; sha256sum pub.tgz  # expect 97da1160af5344534182e72502978374d20875d32c6071cd2dae997be604f7f9
