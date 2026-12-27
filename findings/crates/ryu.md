# crates.io divergence: ryu 1.0.23

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/dtolnay/ryu@f0b52bb194befe6fd242154f2182fafd43a819b8
- published_sha256: 9774ba4a74de5f7b1c1451ed6cd5285a32eddb5cccb8cc655a4e50009e06477f
- rebuilt_sha256: 0e733d1f51c45d6104e6f63a0e9e806c6de39969ab054e6f12fce9f27fe24407
- one_command_rebuild: git fetch --depth 1 origin f0b52bb194befe6fd242154f2182fafd43a819b8 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/ryu-1.0.23.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
