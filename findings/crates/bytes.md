# crates.io divergence: bytes 1.12.2

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/tokio-rs/bytes@67edc2b999d669eb4f471aff576e213dbcb58871
- published_sha256: 776dfebd015e2d8732c684a2c71003674ccb49457b539b9e82151ba38e96dd7c
- rebuilt_sha256: f49d3b82be361e880a33c290f1517d153ebc52b4186069cbff4bf1b38e546aba
- one_command_rebuild: git fetch --depth 1 origin 67edc2b999d669eb4f471aff576e213dbcb58871 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/bytes-1.12.2.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
