# crates.io divergence: tokio 1.54.2

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/tokio-rs/tokio@6eb667dfcfb290b906e40949bb2eccf27a6212fc
- published_sha256: f7702d3d4e86c25d85d951165f46c3ca888d603a63ed730268bec62f60d67312
- rebuilt_sha256: 61d112309c19b0e3a865fb59decb97ae89c41ed24a06a661e7c5aa522029d92b
- one_command_rebuild: git fetch --depth 1 origin 6eb667dfcfb290b906e40949bb2eccf27a6212fc && git checkout FETCH_HEAD; cd tokio; cargo package --no-verify --allow-dirty; sha256sum target/package/tokio-1.54.2.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
