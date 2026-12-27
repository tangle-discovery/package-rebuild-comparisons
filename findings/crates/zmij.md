# crates.io divergence: zmij 1.0.23

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/dtolnay/zmij@7b7cc48b58028e8af7be87e94c0c1c8936f1a57c
- published_sha256: 29666d0abbfad1e3dc4dcf6144730dd3a3ab225bbbdac83319345b1b44ccfc1b
- rebuilt_sha256: ba2ace9906b813fc41dcc317ed05888c6cfc3cc8337e4c282432bfe1bcaa24f9
- one_command_rebuild: git fetch --depth 1 origin 7b7cc48b58028e8af7be87e94c0c1c8936f1a57c && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/zmij-1.0.23.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
