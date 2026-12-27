# crates.io divergence: regex 1.13.2

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/rust-lang/regex@4226f214c56e584304520adb9080bcc4c792390e
- published_sha256: 9807af0e638c12e753aa1b4e601791bf2a8f71274023c8bbeec12fc149950857
- rebuilt_sha256: be0ab11e7940bff63d86f597fa64b91a518f50c496ad112c46a68ee15748e94b
- one_command_rebuild: git fetch --depth 1 origin 4226f214c56e584304520adb9080bcc4c792390e && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/regex-1.13.2.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
