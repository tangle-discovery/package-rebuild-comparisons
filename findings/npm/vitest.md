# npm vitest@5.1.2

- package: vitest
- version: 5.1.2
- source_ref: v5.1.2(tag)
- repository: git+https://github.com/vitest-dev/vitest.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: manifest_version_mismatch
- oss_rebuild_attestation: no-attestation
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/vitest-dev/vitest.git; git checkout v5.1.2(tag); npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=81, files_only_rebuilt=0, same-path changed=1. Changed: ./package.json
- evidence: published_sha256=21246a7d0ab49662b155a18908f844fd7e69c88c010a839c2b777737e479123c; rebuilt_sha256=99678baa94871356fb85faba0ef814f301761fc086a270f95502ba03054eeb60; files_only_published=81; files_only_rebuilt=0; files_changed=1
- recheck_hint: curl -sSL https://registry.npmjs.org/vitest/-/vitest-5.1.2.tgz -o pub.tgz; sha256sum pub.tgz  # expect 21246a7d0ab49662b155a18908f844fd7e69c88c010a839c2b777737e479123c
