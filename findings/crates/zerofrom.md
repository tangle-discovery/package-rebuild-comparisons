# crates.io divergence: zerofrom 0.1.8

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/unicode-org/icu4x@e9575f7e4b5aeddfeeb87ada5d3e715950e8233e
- published_sha256: 0ec05a11813ea801ff6d75110ad09cd0824ddba17dfe17128ea0d5f68e6c5272
- rebuilt_sha256: 0593931c593087376c12aa54489ce474df95302613b1a8e14782bc40b89efaf5
- one_command_rebuild: git fetch --depth 1 origin e9575f7e4b5aeddfeeb87ada5d3e715950e8233e && git checkout FETCH_HEAD; cd utils/zerofrom; cargo package --no-verify --allow-dirty; sha256sum target/package/zerofrom-0.1.8.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
