# crates.io divergence: rustix 1.1.6

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/bytecodealliance/rustix@4a563ad698b2c20ff848515821023d2265a788d0
- published_sha256: e5e76742e5294153d4dde1207dbec5bdd81eef6fabdc0d2118babadabfd858aa
- rebuilt_sha256: c86df9ca46eaef52c401d660df3207e67c7a37c86b3a65806762c89897c514fc
- one_command_rebuild: git fetch --depth 1 origin 4a563ad698b2c20ff848515821023d2265a788d0 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/rustix-1.1.6.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
