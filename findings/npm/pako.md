# npm pako@3.0.3

- package: pako
- version: 3.0.3
- source_ref: d0101a9cf08e5260d962e47d1a095f530231e61d
- repository: git+https://github.com/nodeca/pako.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: published_has_extra_files
- oss_rebuild_attestation: attested:22
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/nodeca/pako.git; git checkout d0101a9cf08e5260d962e47d1a095f530231e61d; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=17, files_only_rebuilt=0, same-path changed=0.
- evidence: published_sha256=50623ace3ae006597034b699a643bd5295fb064eab6fcd12b6587e7292f977aa; rebuilt_sha256=eb701b6baf2ea28db9ade5f4f851e0172d9c6dc7b42837105d3bea4207390950; files_only_published=17; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/pako/-/pako-3.0.3.tgz -o pub.tgz; sha256sum pub.tgz  # expect 50623ace3ae006597034b699a643bd5295fb064eab6fcd12b6587e7292f977aa
