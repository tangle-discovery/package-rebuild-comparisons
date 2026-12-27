# crates.io divergence: num-integer 0.1.47

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/rust-num/num-integer@765fd9b3eb9397471d41b9f613e530f6d9d6383f
- published_sha256: 7ce2d95d4b3734dc35aa2f45e1aa22cd416814592a4f9d9205e11affd5b8e10b
- rebuilt_sha256: 7d39f6cca15aceef5142f0cb67bb218bdc3576e9680e13e56fbb4440847d2c4b
- one_command_rebuild: git fetch --depth 1 origin 765fd9b3eb9397471d41b9f613e530f6d9d6383f && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/num-integer-0.1.47.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
