# npm flat-cache@6.1.25

- package: flat-cache
- version: 6.1.25
- source_ref: v6.1.25(tag)
- repository: git+https://github.com/jaredwray/cacheable.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: published_has_extra_files
- oss_rebuild_attestation: no-attestation
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/jaredwray/cacheable.git; git checkout v6.1.25(tag); npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=4, files_only_rebuilt=0, same-path changed=1. Changed: ./package.json
- evidence: published_sha256=694a2efe2c45d49143fb62e441cc2f8faa17ab1c25d4a68f658971c71a1070eb; rebuilt_sha256=42da25df3e3c5c02fbf98e6f87fadeea33474aa557e9963e3c9ee3403c601862; files_only_published=4; files_only_rebuilt=0; files_changed=1
- recheck_hint: curl -sSL https://registry.npmjs.org/flat-cache/-/flat-cache-6.1.25.tgz -o pub.tgz; sha256sum pub.tgz  # expect 694a2efe2c45d49143fb62e441cc2f8faa17ab1c25d4a68f658971c71a1070eb
