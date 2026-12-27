# npm gensync@1.0.0-beta.2

- package: gensync
- version: 1.0.0-beta.2
- source_ref: a182868db47da283a1a044cb15bfd388697a632f
- repository: git+https://github.com/loganfsmyth/gensync.git
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- oss_rebuild_attestation: no-attestation
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/loganfsmyth/gensync.git; git checkout a182868db47da283a1a044cb15bfd388697a632f; npm pack --ignore-scripts`
- diff_summary: Extracted file trees identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS and tar metadata), so the tarball sha256 differs.
- evidence: published_sha256=df9f92ef26a35d4f92cb8a73415dfea8dadaf294a03e60e4d176df82f38d17c9; rebuilt_sha256=ae165fe13561d6d4f5a6a9d43f4931d0955f5353d001f08be336094cad3bab6d; files_only_published=0; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/gensync/-/gensync-1.0.0-beta.2.tgz -o pub.tgz; sha256sum pub.tgz  # expect df9f92ef26a35d4f92cb8a73415dfea8dadaf294a03e60e4d176df82f38d17c9
