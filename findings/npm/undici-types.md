# npm undici-types@8.14.1

- package: undici-types
- version: 8.14.1
- source_ref: 25e65a1af44afaa2e1d4c616a5f66b0ed758145f
- repository: git+https://github.com/nodejs/undici.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: artifact_built_not_in_source
- oss_rebuild_attestation: no-attestation
- method: declared build path (install + build + pack)
- one_command_rebuild: `git clone git+https://github.com/nodejs/undici.git; git checkout 25e65a1af44afaa2e1d4c616a5f66b0ed758145f; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=44, files_only_rebuilt=214, same-path changed=3. Changed: ./README.md, ./index.d.ts, ./package.json
- evidence: published_sha256=9e05eb35791cf4db86a35f696209040d0964378c6da428c32d99b46cd29b1992; rebuilt_sha256=9819815615cee4bb63cdab40ae6cc46b5956970c001ba6b27670338de42c1979; files_only_published=44; files_only_rebuilt=214; files_changed=3
- recheck_hint: curl -sSL https://registry.npmjs.org/undici-types/-/undici-types-8.14.1.tgz -o pub.tgz; sha256sum pub.tgz  # expect 9e05eb35791cf4db86a35f696209040d0964378c6da428c32d99b46cd29b1992
