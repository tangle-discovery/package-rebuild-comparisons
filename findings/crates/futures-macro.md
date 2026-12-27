# crates.io divergence: futures-macro 0.3.34

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/rust-lang/futures-rs@705e6b5c0f06535b1aac1cb1989a172b3d45be8c
- published_sha256: 9fb9654ba8355388abeb8dcb4fc62f511300867002afc858860463bdd9fe0c44
- rebuilt_sha256: e2d614ad6158820539b47b167116ddb324a0f52d62bbc2d37c38b2cab44eb43c
- one_command_rebuild: git fetch --depth 1 origin 705e6b5c0f06535b1aac1cb1989a172b3d45be8c && git checkout FETCH_HEAD; cd futures-macro; cargo package --no-verify --allow-dirty; sha256sum target/package/futures-macro-0.3.34.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
