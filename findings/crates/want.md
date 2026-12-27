# crates.io divergence: want 0.3.2

- cause_class: dependency_version; rebuilt: yes; identical: no; file_level: files_differ (Cargo.lock only)
- source_ref: https://github.com/seanmonstar/want@322291ce5a87c72ecfd83d383d0d7f5245cf72c6
- published_sha256: ec4cdd0dd910afe868b7ef477227d8d538b46b3075031afee8a9f2acb0a2ed0b
- rebuilt_sha256: 6278d4cd2d223fc1dacc0746f4b8b63d65350f59b1a9c59b09491d04fc903429
- one_command_rebuild: git fetch --depth 1 origin 322291ce5a87c72ecfd83d383d0d7f5245cf72c6 && git checkout FETCH_HEAD; cd .; cargo package --no-verify --allow-dirty; sha256sum target/package/want-0.3.2.crate
- diff_summary: only the embedded Cargo.lock differs; cargo re-resolved dependencies against the live index at package time (no committed lock). file tree otherwise identical.
- recheck_hint: redo the one-command rebuild at the recorded sha and compare sha256 to the published checksum.
