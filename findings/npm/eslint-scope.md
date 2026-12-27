# npm eslint-scope@9.1.3

- package: eslint-scope
- version: 9.1.3
- source_ref: 74c5949121d1d4d8a711711edb6635d79c4b9eb7
- repository: git+https://github.com/eslint/js.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: published_has_extra_files
- oss_rebuild_attestation: attested:13
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/eslint/js.git; git checkout 74c5949121d1d4d8a711711edb6635d79c4b9eb7; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=1, files_only_rebuilt=0, same-path changed=0.
- evidence: published_sha256=f2d7e9487e82ee6e20695a6ecc8ffca1f555e083e39da11c675cc8b8dca43640; rebuilt_sha256=f1a45aafdd556ac937e39ee81c68eb2defdebaa5882fd8d7f48f92622aa18f21; files_only_published=1; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/eslint-scope/-/eslint-scope-9.1.3.tgz -o pub.tgz; sha256sum pub.tgz  # expect f2d7e9487e82ee6e20695a6ecc8ffca1f555e083e39da11c675cc8b8dca43640
