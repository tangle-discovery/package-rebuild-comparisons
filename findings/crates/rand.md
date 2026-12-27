# crates.io divergence: rand 0.10.5

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/rust-random/rand@8833a502d339ae0a6a2be6272d5404a5b6eb8d54
- published_sha256: c3c39e495a89562f371647a166266ac5e2e5e1734a9961edbf41222eab2697d7
- rebuilt_sha256: 80b6233870bcaa99e136f0da44d5233840264278d7b82a7d625fe959c5605a17
- one_command_rebuild: git fetch --depth 1 origin 8833a502d339ae0a6a2be6272d5404a5b6eb8d54 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/rand-0.10.5.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
