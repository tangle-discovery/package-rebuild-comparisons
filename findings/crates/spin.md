# crates.io divergence: spin 0.12.3

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://codeberg.org/zesterer/spin@7c335e36204fb367bcd524764e4a1fa829aae058
- published_sha256: 0134f9043ed38b087ac4f7d4af44c79e2c9e5094421fe3164f435ce585953b10
- rebuilt_sha256: 6832912b67bc514c8d72d76c97663e8142e09a4b0d85805ed65a12c87f44ca6f
- one_command_rebuild: git fetch --depth 1 origin 7c335e36204fb367bcd524764e4a1fa829aae058 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/spin-0.12.3.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
