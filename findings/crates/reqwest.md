# crates.io divergence: reqwest 0.13.5

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/seanmonstar/reqwest@de55373434f07f42926599dbb5a88550d8e55112
- published_sha256: 16a1cfa75cc186dd73d5818e510e042e40927bccc9c236b061cea97e1eb08029
- rebuilt_sha256: 630362eed0a4443f7f55a1f6560ed02a70c3b129d761d2db963e29afb8d99a6b
- one_command_rebuild: git fetch --depth 1 origin de55373434f07f42926599dbb5a88550d8e55112 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/reqwest-0.13.5.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
