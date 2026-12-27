# crates.io divergence: tracing-subscriber 0.3.24

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/tokio-rs/tracing@10f1f242e65818bf17ef9b8d3367853fc58be804
- published_sha256: 9e98ad6ef3fc67ef03a0d0907ced80cb96de58862a9bcca4cb7b97405178c213
- rebuilt_sha256: 572625bb34ac1dd4242828ebc9ad9b75aa04ee54b8497553c6d7b600e8e70b7d
- one_command_rebuild: git fetch --depth 1 origin 10f1f242e65818bf17ef9b8d3367853fc58be804 && git checkout FETCH_HEAD; cd tracing-subscriber; cargo package --no-verify --allow-dirty; sha256sum target/package/tracing-subscriber-0.3.24.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
