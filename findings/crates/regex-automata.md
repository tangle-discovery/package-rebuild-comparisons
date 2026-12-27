# crates.io divergence: regex-automata 0.4.19

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/rust-lang/regex@4226f214c56e584304520adb9080bcc4c792390e
- published_sha256: 41d60ef07df457506a0a1a2073112eb4aae5733dbd2813c3da77d1b0fd441158
- rebuilt_sha256: 3bccd6ace838874185dc85fa0022c6ef7987388515d14f27d06932bc03a0a875
- one_command_rebuild: git fetch --depth 1 origin 4226f214c56e584304520adb9080bcc4c792390e && git checkout FETCH_HEAD; cd regex-automata; cargo package --no-verify --allow-dirty; sha256sum target/package/regex-automata-0.4.19.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
