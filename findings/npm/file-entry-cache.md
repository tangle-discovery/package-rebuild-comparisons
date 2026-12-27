# npm file-entry-cache@11.1.7

- package: file-entry-cache
- version: 11.1.7
- source_ref: v11.1.7(tag)
- repository: git+https://github.com/jaredwray/cacheable.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: published_has_extra_files
- oss_rebuild_attestation: no-attestation
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/jaredwray/cacheable.git; git checkout v11.1.7(tag); npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=4, files_only_rebuilt=0, same-path changed=1. Changed: ./package.json
- evidence: published_sha256=d00d697fd1e8d33c071dc7a7f4173ab4f283b6e5619611b525f0f2a5a4dcb0e3; rebuilt_sha256=6a40175338d67f36a700ed76f94599f3095de1ee4c25295352417fec5fdb152f; files_only_published=4; files_only_rebuilt=0; files_changed=1
- recheck_hint: curl -sSL https://registry.npmjs.org/file-entry-cache/-/file-entry-cache-11.1.7.tgz -o pub.tgz; sha256sum pub.tgz  # expect d00d697fd1e8d33c071dc7a7f4173ab4f283b6e5619611b525f0f2a5a4dcb0e3
