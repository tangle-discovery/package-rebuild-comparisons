# crates.io divergence: http 1.6.0

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/hyperium/http@91b02a18413b9fe27eab7c1978953abb6445be7d
- published_sha256: a07dc2d082802d1782faa5b3c8ac252f3a4fc89f51e76c3f37dc2d1a5b857c05
- rebuilt_sha256: 1d9fd2faeba6841334cd017b35e83e0c276539d49362035ecccb464cefb7b1c7
- one_command_rebuild: git fetch --depth 1 origin 91b02a18413b9fe27eab7c1978953abb6445be7d && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/http-1.6.0.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
