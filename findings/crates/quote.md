# crates.io divergence: quote 1.0.47

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/dtolnay/quote@723dcb47d3f0ddc896e17287c8a8d3f2ea2317d5
- published_sha256: 1fbf4db142a473a8d80c26bbf18454ed458bf8d26c8219c331daecfdbd079001
- rebuilt_sha256: d40ba057938557e0081e0fae89607b0b2433344ac5ea47205f0316f28c3e0377
- one_command_rebuild: git fetch --depth 1 origin 723dcb47d3f0ddc896e17287c8a8d3f2ea2317d5 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/quote-1.0.47.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
