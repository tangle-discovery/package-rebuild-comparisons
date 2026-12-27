# crates.io divergence: aho-corasick 1.1.5

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/BurntSushi/aho-corasick@5178060ce73d91938f8582d0360e3be031380440
- published_sha256: c982642fa9e8606056828ee9a8505737230110bb1099153c79efe865c59d12ba
- rebuilt_sha256: 67018cb62ce57b2b38fb4bef1f11365137b46cde8bb38016fe318914544459d4
- one_command_rebuild: git fetch --depth 1 origin 5178060ce73d91938f8582d0360e3be031380440 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/aho-corasick-1.1.5.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
