# crates.io divergence: walkdir 3.1.1

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/BurntSushi/walkdir@b060d3a17dc1cae51281120a711aa24c55487899
- published_sha256: d99cfc326f8bdfc7d9b8db9c2f02873a493eb56853f75a568893b4a9eaa843c2
- rebuilt_sha256: 480e9acbbfb51212a1f98a07d76ee5d0692d75bdec5af076c532b2f26708e6f7
- one_command_rebuild: git fetch --depth 1 origin b060d3a17dc1cae51281120a711aa24c55487899 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/walkdir-3.1.1.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
