# crates.io divergence: chrono 0.4.46

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/chronotope/chrono@99a1d562396591b6b6785c976a902596aa1a0d27
- published_sha256: 5431821880927e54cba8ee9780c01a498b96e7ae3e8fc9916bdd85c073c1e8cb
- rebuilt_sha256: 6b59c1cd337b543bdee25cf50dc7851cbc38b6cb1432c4c79af64af26f239259
- one_command_rebuild: git fetch --depth 1 origin 99a1d562396591b6b6785c976a902596aa1a0d27 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/chrono-0.4.46.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
