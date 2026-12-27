# npm typescript@7.1.2

- package: typescript
- version: 7.1.2
- source_ref: 715a8bf8d11b6ffac48be74167ea8caefa09e7a7
- repository: git+https://github.com/microsoft/TypeScript.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: manifest_version_mismatch
- oss_rebuild_attestation: no-attestation
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/microsoft/TypeScript.git; git checkout 715a8bf8d11b6ffac48be74167ea8caefa09e7a7; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=380, files_only_rebuilt=69764, same-path changed=1. Changed: ./package.json
- evidence: published_sha256=872601793d27fede54afa4842ee90c697f2c7406e08481a67b78ed0e8474a79a; rebuilt_sha256=1c855c32a08f0cb8f2cbd3eb5de3a5d70e934c2a2c7822a995bacf871271c44e; files_only_published=380; files_only_rebuilt=69764; files_changed=1
- recheck_hint: curl -sSL https://registry.npmjs.org/typescript/-/typescript-7.1.2.tgz -o pub.tgz; sha256sum pub.tgz  # expect 872601793d27fede54afa4842ee90c697f2c7406e08481a67b78ed0e8474a79a
