# crates.io divergence: ipnet 2.12.3

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/krisprice/ipnet@2993c8b05f14a72bc7c719059be1bc2117087ac3
- published_sha256: 007d6e6b91097094791302ccc6cd0588e0700ddac5c6829035bcd71eff4dc433
- rebuilt_sha256: 4a62cf40af53078059b16480975e1c6201174c1704e93984eae8d7c75ad45c77
- one_command_rebuild: git fetch --depth 1 origin 2993c8b05f14a72bc7c719059be1bc2117087ac3 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/ipnet-2.12.3.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
