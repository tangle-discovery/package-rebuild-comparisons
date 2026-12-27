# crates.io divergence: hyper 1.13.1

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/hyperium/hyper@16ac4b5f42b0933d95ae9782c635d5d4c7173afc
- published_sha256: 0b4103e2402359816f712c8d94e2258d6a1af36030e67bdec27448b22526eb0c
- rebuilt_sha256: 2663a111456406813f9406959bdbf5ff833d149b78e079245f830f609ac3ffe9
- one_command_rebuild: git fetch --depth 1 origin 16ac4b5f42b0933d95ae9782c635d5d4c7173afc && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/hyper-1.13.1.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
