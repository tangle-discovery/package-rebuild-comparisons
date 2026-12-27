# crates.io divergence: fastrand 2.5.0

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/smol-rs/fastrand@7a1cc2c69ebde6cb3442809213db3fe19a2cb0ba
- published_sha256: da7c62ceae207dd37ea5b845da6a0696c799f85e97da1ab5b7910be3c1c80223
- rebuilt_sha256: c3d12ad80a33886a4f2885a9dbb0f6f5e4067daabea4faab005011c73b5443c7
- one_command_rebuild: git fetch --depth 1 origin 7a1cc2c69ebde6cb3442809213db3fe19a2cb0ba && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/fastrand-2.5.0.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
