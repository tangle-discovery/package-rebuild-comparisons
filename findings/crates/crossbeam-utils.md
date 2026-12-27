# crates.io divergence: crossbeam-utils 0.8.23

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/crossbeam-rs/crossbeam@2920c984290229ab4e0ca0452ef09e48a82063f3
- published_sha256: a31eee39dddec8330830986fcd7625edb5a24ec90ea038215273bbc3adb08ac6
- rebuilt_sha256: bb8efd256131b2192a0377096133dafb303bdbc4e0ae58c2b462b4781ad14248
- one_command_rebuild: git fetch --depth 1 origin 2920c984290229ab4e0ca0452ef09e48a82063f3 && git checkout FETCH_HEAD; cd crossbeam-utils; cargo package --no-verify --allow-dirty; sha256sum target/package/crossbeam-utils-0.8.23.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
