# crates.io divergence: either 1.19.0

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/rayon-rs/either@1e4326df5972eb4a0ced66cb3b67fa0c5aca8493
- published_sha256: 0e9c71c2167ca323c882b99918929403426e2373ea17242ff5653e0d5e1058be
- rebuilt_sha256: fd76282fda21a26819a10d7890cf7849a50788a35c707d2458c85a29296ab320
- one_command_rebuild: git fetch --depth 1 origin 1e4326df5972eb4a0ced66cb3b67fa0c5aca8493 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/either-1.19.0.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
