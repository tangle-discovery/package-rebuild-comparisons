# crates.io divergence: tower 0.5.3

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/tower-rs/tower@4b0a6b0e688bd177eb2c9c97f5268dd9703c66fc
- published_sha256: ebe5ef63511595f1344e2d5cfa636d973292adc0eec1f0ad45fae9f0851ab1d4
- rebuilt_sha256: 86d80c12fc337e6d01be5b2e23c6337e3f06d6c97da7c4e6f62c20e3129ddd91
- one_command_rebuild: git fetch --depth 1 origin 4b0a6b0e688bd177eb2c9c97f5268dd9703c66fc && git checkout FETCH_HEAD; cd tower; cargo package --no-verify --allow-dirty; sha256sum target/package/tower-0.5.3.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
