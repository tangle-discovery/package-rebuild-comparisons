# npm normalize-path@3.0.0

- package: normalize-path
- version: 3.0.0
- source_ref: 0979eb807a1725d83d5a996347d41067cf773d1f
- repository: git+https://github.com/jonschlinkert/normalize-path.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: manifest_version_mismatch
- oss_rebuild_attestation: attested:8
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/jonschlinkert/normalize-path.git; git checkout 0979eb807a1725d83d5a996347d41067cf773d1f; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=0, files_only_rebuilt=0, same-path changed=1. Changed: ./package.json
- evidence: published_sha256=0b983cca55c555cdc0e919ed5ecd0e4648f6e303f9dffeb449f1ad760d4f84fe; rebuilt_sha256=5c37646b422d60a1dec26fd21bb6b1708f61877556692f8bc28e94048db5dd2c; files_only_published=0; files_only_rebuilt=0; files_changed=1
- recheck_hint: curl -sSL https://registry.npmjs.org/normalize-path/-/normalize-path-3.0.0.tgz -o pub.tgz; sha256sum pub.tgz  # expect 0b983cca55c555cdc0e919ed5ecd0e4648f6e303f9dffeb449f1ad760d4f84fe
