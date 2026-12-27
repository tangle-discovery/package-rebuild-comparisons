# npm isexe@4.0.0

- package: isexe
- version: 4.0.0
- source_ref: 2e7df7dabc4f68e88cf6b32b9029225ba52c6b0c
- repository: git+https://github.com/isaacs/isexe.git
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- oss_rebuild_attestation: attested:6
- method: declared build path (install + build + pack)
- one_command_rebuild: `git clone git+https://github.com/isaacs/isexe.git; git checkout 2e7df7dabc4f68e88cf6b32b9029225ba52c6b0c; npm pack --ignore-scripts`
- diff_summary: Extracted file trees identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS and tar metadata), so the tarball sha256 differs.
- evidence: published_sha256=c33d5be3c3ae9b9932eb3192f00f754673341b0fd427be653834192620bb28a2; rebuilt_sha256=aac22dee4176b750516b1cda16c111865b2ce38463744da63d3bfb7094473ca7; files_only_published=0; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/isexe/-/isexe-4.0.0.tgz -o pub.tgz; sha256sum pub.tgz  # expect c33d5be3c3ae9b9932eb3192f00f754673341b0fd427be653834192620bb28a2
