# crates.io divergence: once_cell 1.21.4

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/matklad/once_cell@80fe900b21f6d76c1a2ed74d3343e8a3a88c46d0
- published_sha256: 9f7c3e4beb33f85d45ae3e3a1792185706c8e16d043238c593331cc7cd313b50
- rebuilt_sha256: 8897e8c1f8e37174e5e222e5c546fe1ef38b0c9931907b90bea7d7ace530e3c9
- one_command_rebuild: git fetch --depth 1 origin 80fe900b21f6d76c1a2ed74d3343e8a3a88c46d0 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/once_cell-1.21.4.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
