# crates.io divergence: strum 0.28.0

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/Peternator7/strum@7376771128834d28bb9beba5c39846cba62e71ec
- published_sha256: 9628de9b8791db39ceda2b119bbe13134770b56c138ec1d3af810d045c04f9bd
- rebuilt_sha256: b41e6666cb919ee901b3f7f20bf88d03a67c5109ade0a1310e51cb04e7e98d3e
- one_command_rebuild: git fetch --depth 1 origin 7376771128834d28bb9beba5c39846cba62e71ec && git checkout FETCH_HEAD; cd strum; cargo package --no-verify --allow-dirty; sha256sum target/package/strum-0.28.0.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
