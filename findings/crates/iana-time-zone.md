# crates.io divergence: iana-time-zone 0.1.65

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/strawlab/iana-time-zone@3726968181ae67d95c8de2f750a95b9c703ae4c8
- published_sha256: e31bc9ad994ba00e440a8aa5c9ef0ec67d5cb5e5cb0cc7f8b744a35b389cc470
- rebuilt_sha256: f2a09dc84cc7b11e32e070d542d2505749e5f0efee84ccbdb136709cdf643070
- one_command_rebuild: git fetch --depth 1 origin 3726968181ae67d95c8de2f750a95b9c703ae4c8 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/iana-time-zone-0.1.65.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
