# crates.io divergence: linux-raw-sys 0.12.1

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/sunfishcode/linux-raw-sys@0e2918cf3e366d9c923d4ca05f169b49d826db56
- published_sha256: 32a66949e030da00e8c7d4434b251670a91556f4144941d37452769c25d58a53
- rebuilt_sha256: d3b2050716c94136f0aa27d9161e80344d81786badbd7267001955b4a7822870
- one_command_rebuild: git fetch --depth 1 origin 0e2918cf3e366d9c923d4ca05f169b49d826db56 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/linux-raw-sys-0.12.1.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
