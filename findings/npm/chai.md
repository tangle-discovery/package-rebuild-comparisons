# npm chai@6.3.0

- package: chai
- version: 6.3.0
- source_ref: d86de2a9519bdd0d89aa64c9fbcc0e880513b153
- repository: git+https://github.com/chaijs/chai.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: manifest_version_mismatch
- oss_rebuild_attestation: attested:65
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/chaijs/chai.git; git checkout d86de2a9519bdd0d89aa64c9fbcc0e880513b153; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=1, files_only_rebuilt=0, same-path changed=1. Changed: ./package.json
- evidence: published_sha256=ef5457b2ab9e011093f47f104fecc94e5b36ce729fdba6fbc8b0ce316c2e8f60; rebuilt_sha256=f9dc292050d8fd7558c6bd22fb4324ad81887c3678e1a544d10ce94411c68751; files_only_published=1; files_only_rebuilt=0; files_changed=1
- recheck_hint: curl -sSL https://registry.npmjs.org/chai/-/chai-6.3.0.tgz -o pub.tgz; sha256sum pub.tgz  # expect ef5457b2ab9e011093f47f104fecc94e5b36ce729fdba6fbc8b0ce316c2e8f60
