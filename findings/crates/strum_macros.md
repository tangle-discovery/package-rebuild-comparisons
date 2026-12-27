# crates.io divergence: strum_macros 0.28.0

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/Peternator7/strum@7376771128834d28bb9beba5c39846cba62e71ec
- published_sha256: ab85eea0270ee17587ed4156089e10b9e6880ee688791d45a905f5b1ca36f664
- rebuilt_sha256: 4977af76f20c8583e141fe2f4a542a1989c043d5eb40b1abcaf431593ba7e114
- one_command_rebuild: git fetch --depth 1 origin 7376771128834d28bb9beba5c39846cba62e71ec && git checkout FETCH_HEAD; cd strum_macros; cargo package --no-verify --allow-dirty; sha256sum target/package/strum_macros-0.28.0.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
