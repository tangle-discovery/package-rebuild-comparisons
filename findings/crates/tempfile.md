# crates.io divergence: tempfile 3.27.0

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/Stebalien/tempfile@5c8fa12eb584931b4f1bccfde87eb72fbfa7dc61
- published_sha256: 32497e9a4c7b38532efcdebeef879707aa9f794296a4f0244f6f69e9bc8574bd
- rebuilt_sha256: 9428cc7980968f64de1edf3bf9ecf6cbd89fcd049bd39279785a547472d55eb8
- one_command_rebuild: git fetch --depth 1 origin 5c8fa12eb584931b4f1bccfde87eb72fbfa7dc61 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/tempfile-3.27.0.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
