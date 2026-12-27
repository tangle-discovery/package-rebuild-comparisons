# crates.io divergence: flate2 1.1.11

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/rust-lang/flate2-rs@cd06529164c5447958f309e649ffe6c9d6329865
- published_sha256: 626d4928326b646e70f65ed36fc7cf9f206bdb68a0019ee7c6b4709da4e084c4
- rebuilt_sha256: 9e85cb7770a8931c04bce1d17fc8b30134eec21ef1e1a3b0d85b3f97e866e161
- one_command_rebuild: git fetch --depth 1 origin cd06529164c5447958f309e649ffe6c9d6329865 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/flate2-1.1.11.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
