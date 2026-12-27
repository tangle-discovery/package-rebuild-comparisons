# npm zod@4.6.7

- package: zod
- version: 4.6.7
- source_ref: b500a2ee95134f81d74da7911d7378dd2853d042
- repository: git+https://github.com/colinhacks/zod.git
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: published_has_extra_files
- oss_rebuild_attestation: no-attestation
- method: minimal pack (git checkout gitHead; npm pack --ignore-scripts)
- one_command_rebuild: `git clone git+https://github.com/colinhacks/zod.git; git checkout b500a2ee95134f81d74da7911d7378dd2853d042; npm pack --ignore-scripts`
- diff_summary: File tree differs: files_only_published=505, files_only_rebuilt=0, same-path changed=0.
- evidence: published_sha256=84efd155bed93270286e793fc951be270b536cbd5b0eeb111f0fa3967201d698; rebuilt_sha256=17f7799920d3cad67f4bcf8b4013eb12f45b8a953278af0a22bf8721f310ad91; files_only_published=505; files_only_rebuilt=0; files_changed=0
- recheck_hint: curl -sSL https://registry.npmjs.org/zod/-/zod-4.6.7.tgz -o pub.tgz; sha256sum pub.tgz  # expect 84efd155bed93270286e793fc951be270b536cbd5b0eeb111f0fa3967201d698
