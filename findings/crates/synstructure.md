# crates.io divergence: synstructure 0.14.0

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/mystor/synstructure@30cfafe36e42405e717a8e55da042a2835a698d7
- published_sha256: 901704edd0dfe137f1987838ee4f259e4e063c31371bdb423f7ae38ec6f77f02
- rebuilt_sha256: 930e9a5586cabd2ed243ddde9a66bc2a60105c0e6392d95f215d8f45eda9cb5c
- one_command_rebuild: git fetch --depth 1 origin 30cfafe36e42405e717a8e55da042a2835a698d7 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/synstructure-0.14.0.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
