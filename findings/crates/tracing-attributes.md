# crates.io divergence: tracing-attributes 0.1.32

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/tokio-rs/tracing@501518429e224776e5b1d93f00f857d2ffd581a4
- published_sha256: a1bf18edb3c3149ac77584ae2b04ad490ff938f9acf35a61296cf105509fef64
- rebuilt_sha256: 84052d12f549abbdcb9078dd10b6958262890921d667e17db0e193ed69b41f21
- one_command_rebuild: git fetch --depth 1 origin 501518429e224776e5b1d93f00f857d2ffd581a4 && git checkout FETCH_HEAD; cd tracing-attributes; cargo package --no-verify --allow-dirty; sha256sum target/package/tracing-attributes-0.1.32.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
