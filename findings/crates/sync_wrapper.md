# crates.io divergence: sync_wrapper 1.0.3

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/Actyx/sync_wrapper@e6c43736820be4432ffcb54567cbfede44952245
- published_sha256: 38e2e59f9899319b8392d162b49e5c1aa92bea310f46378de43eba6e47f5aebb
- rebuilt_sha256: f2076d52724eeace19cce33ce33315a7d7d204ecdc0f3e035fe71baae4d9e11a
- one_command_rebuild: git fetch --depth 1 origin e6c43736820be4432ffcb54567cbfede44952245 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/sync_wrapper-1.0.3.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
