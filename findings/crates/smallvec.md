# crates.io divergence: smallvec 1.16.6

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/smallvec/smallvec@347b5c346168f9648bf4298d6ed49deda7e18aeb
- published_sha256: 3244542535d5de959d90ec55d1b5ff0fd2bb7b1310223907d5f11932847f7b59
- rebuilt_sha256: 539e36366e1822da47509f80c1fe1abbcc68675bd5e294c41e0957fbc29a156f
- one_command_rebuild: git fetch --depth 1 origin 347b5c346168f9648bf4298d6ed49deda7e18aeb && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/smallvec-1.16.6.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
