# crates.io divergence: darling 0.24.1

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/TedDriggs/darling@6b68cbe74cf5a7684c406f09558afc854022f824
- published_sha256: ed17f5901b6630b993ca003def43f2f8ef4014fc13b047b57aad617ff32bc2ec
- rebuilt_sha256: 0399a4de808a8b956cb0be0437dcb529ef955a0e693107561a6ce87f0c5c528b
- one_command_rebuild: git fetch --depth 1 origin 6b68cbe74cf5a7684c406f09558afc854022f824 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/darling-0.24.1.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
