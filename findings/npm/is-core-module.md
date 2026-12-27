# npm is-core-module@2.19.0

- package: is-core-module
- version: 2.19.0
- source_ref: 316627f505cb246ec4a4ceff704707cf3a8a60d1
- repository: git+https://github.com/inspect-js/is-core-module.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: source_has_extra_files
- oss_rebuild_attestation: attested:25
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/inspect-js/is-core-module.git; git checkout 316627f505cb246ec4a4ceff704707cf3a8a60d1; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=0, files_only_rebuilt=13, same-path changed=0.
- evidence: published_sha256=9642ff07d4cf9c5ac4c8cfc64bb077861a897a66a887ecf130bf34c253a76b87; rebuilt_sha256=741d703a8378475ba871bd5a1bfc73c160f8366934d39f4a542e5ab1bc941948; files_only_published=0; files_only_rebuilt=13; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/is-core-module/-/is-core-module-2.19.0.tgz -o pub.tgz; sha256sum pub.tgz  # expect 9642ff07d4cf9c5ac4c8cfc64bb077861a897a66a887ecf130bf34c253a76b87
