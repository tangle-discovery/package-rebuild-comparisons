# crates.io divergence: displaydoc 0.2.7

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/yaahc/displaydoc@20016487354a96b22a7b97974483ae4f51a1bddc
- published_sha256: c6232dd377dcc64799954cbd3a9bb882e9cdc1308ccd87b1c098f1fb2eaf82a8
- rebuilt_sha256: 968c3d1b1153d469e9b2fa0a0a7e6fab48ac92315a5fed0b4aa510f0db1b4a49
- one_command_rebuild: git fetch --depth 1 origin 20016487354a96b22a7b97974483ae4f51a1bddc && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/displaydoc-0.2.7.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
