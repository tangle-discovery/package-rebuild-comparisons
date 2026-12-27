# crates.io divergence: darling_macro 0.24.1

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/TedDriggs/darling@6b68cbe74cf5a7684c406f09558afc854022f824
- published_sha256: 2ac7135c3ef02b2f7833bbeb1be5ba7f966dcde8a87c6b87f65a778d71a02785
- rebuilt_sha256: 91ac091f122e07b4f78bf58b0bc55d13da97de3aacdf8b3c7a484c7104e6dd1f
- one_command_rebuild: git fetch --depth 1 origin 6b68cbe74cf5a7684c406f09558afc854022f824 && git checkout FETCH_HEAD; cd macro; cargo package --no-verify --allow-dirty; sha256sum target/package/darling_macro-0.24.1.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
