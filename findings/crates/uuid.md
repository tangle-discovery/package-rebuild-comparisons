# crates.io divergence: uuid 1.29.3

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/uuid-rs/uuid@266c044a9cd9845de011251525f45a6bee341774
- published_sha256: 3c14b15dffa2f4bd712103e857140aa04a4f2ff6e955c77d7eb8e53ee02a3b64
- rebuilt_sha256: 5b31f8a5c06034b831245cfe76477f37105d034d2785083ad6f8e9fff8ca11d2
- one_command_rebuild: git fetch --depth 1 origin 266c044a9cd9845de011251525f45a6bee341774 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/uuid-1.29.3.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
