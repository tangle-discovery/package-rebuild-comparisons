# crates.io divergence: futures 0.3.34

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/rust-lang/futures-rs@705e6b5c0f06535b1aac1cb1989a172b3d45be8c
- published_sha256: 9a31d2a3fbaaeb2af2368bbdd904aa8e812d3c04a1ee10d3171f52d556e5d0a3
- rebuilt_sha256: 38d9c28f310a39c26d0910ce272ccb6ae4e1cc26c8bbf9c44f604dff3b617070
- one_command_rebuild: git fetch --depth 1 origin 705e6b5c0f06535b1aac1cb1989a172b3d45be8c && git checkout FETCH_HEAD; cd futures; cargo package --no-verify --allow-dirty; sha256sum target/package/futures-0.3.34.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
