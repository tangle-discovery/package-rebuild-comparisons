# crates.io divergence: syn 3.0.10

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/dtolnay/syn@97ec37dda8a893a460066da694fd1eb7cb30538a
- published_sha256: 4ae9ccbea3a7b0b09443036490c8f34a8b1b760fd345e5c0dae0aac718faea79
- rebuilt_sha256: 7e59844b18d929a6534be1a35b97f94a4ea3628d8ba1cb861c88498e1faadbb1
- one_command_rebuild: git fetch --depth 1 origin 97ec37dda8a893a460066da694fd1eb7cb30538a && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/syn-3.0.10.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
