# crates.io divergence: tokio-macros 2.7.2

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/tokio-rs/tokio@4308c74a65218e8ebea1a84e09c0ba4b0882f881
- published_sha256: 78773a2a397f451582ce068015985c33193cf6dea8b74d2a639fe457b2f07b0e
- rebuilt_sha256: d4ad27ba1f6d276a1b706480b55784d6a177924e674c80aec82d8da73f38adf8
- one_command_rebuild: git fetch --depth 1 origin 4308c74a65218e8ebea1a84e09c0ba4b0882f881 && git checkout FETCH_HEAD; cd tokio-macros; cargo package --no-verify --allow-dirty; sha256sum target/package/tokio-macros-2.7.2.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
