# crates.io divergence: bitflags 2.13.2

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/bitflags/bitflags@80ce9b545acb0bd42150695fc351889cac1d8eb4
- published_sha256: 3ded4057c258ba199e2d26386d3af3780957ecaee6c4ef4041c6b4b8b97c0b06
- rebuilt_sha256: b207968b71f696a0d8c6be86147ff751f0c75b9e4f3bb96557b44fdbb50ebe6d
- one_command_rebuild: git fetch --depth 1 origin 80ce9b545acb0bd42150695fc351889cac1d8eb4 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/bitflags-2.13.2.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
