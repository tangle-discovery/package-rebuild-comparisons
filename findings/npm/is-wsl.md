# npm is-wsl@3.1.1

- package: is-wsl
- version: 3.1.1
- source_ref: d2ffb4a9844a590a53e14fb0c5e4762b3fdffaf3
- repository: git+https://github.com/sindresorhus/is-wsl.git
- rebuilt: yes
- identical: no
- file_level: tree_equal
- cause_class: compression_metadata
- oss_rebuild_attestation: attested:9
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/sindresorhus/is-wsl.git; git checkout d2ffb4a9844a590a53e14fb0c5e4762b3fdffaf3; npm pack --ignore-scripts`
- diff_summary: Extracted file trees identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS and tar metadata), so the tarball sha256 differs.
- evidence: published_sha256=f0f93f9796c2e768a487a35bbe8f96c0b703edeb01add088686ba91a72b92eb2; rebuilt_sha256=27fdfa410f52e0e1b971e99ea7feaca88c197eb46a5e082f81eecef86441bd03; files_only_published=0; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/is-wsl/-/is-wsl-3.1.1.tgz -o pub.tgz; sha256sum pub.tgz  # expect f0f93f9796c2e768a487a35bbe8f96c0b703edeb01add088686ba91a72b92eb2
