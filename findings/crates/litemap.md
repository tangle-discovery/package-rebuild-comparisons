# crates.io divergence: litemap 0.8.3

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/unicode-org/icu4x@a14f2dad852be26bad277ae704abf27a15cbfed1
- published_sha256: 47d9d19d1d6efa0109d2f65ff4c85cddd50bd572e5a00127ab10987290bcefae
- rebuilt_sha256: 033d7ea9cfebc5de58f7d67924a39cbaf5b27570e41936ff76e72c74d15bf311
- one_command_rebuild: git fetch --depth 1 origin a14f2dad852be26bad277ae704abf27a15cbfed1 && git checkout FETCH_HEAD; cd utils/litemap; cargo package --no-verify --allow-dirty; sha256sum target/package/litemap-0.8.3.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
