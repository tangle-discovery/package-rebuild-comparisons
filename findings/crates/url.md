# crates.io divergence: url 2.5.9

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/servo/rust-url@ad1c66cbff6e318393d872641e30589ff9687b9c
- published_sha256: f00cd2407bb42c0ef17be88d4cf020f5cceffd121665bac9b8b9493a369b3b1a
- rebuilt_sha256: b85c091db91fe7d68ed5575961191a455fa6d1dfb295208a4cfe14f50e66d39c
- one_command_rebuild: git fetch --depth 1 origin ad1c66cbff6e318393d872641e30589ff9687b9c && git checkout FETCH_HEAD; cd url; cargo package --no-verify --allow-dirty; sha256sum target/package/url-2.5.9.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
