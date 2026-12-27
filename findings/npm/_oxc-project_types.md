# npm divergence finding - @oxc-project/types@0.163.0

- package: @oxc-project/types
- version: 0.163.0
- source_ref: fb1f146b8c52beeda053eca28fc0cf0fb48b7c9d (ref `refs/heads/main`). The npm registry version manifest has `gitHead: null` for this version, so the ref is resolved from the npm SLSA provenance attestation `resolvedDependencies[].digest.gitCommit` (buildType workflow ref `refs/heads/main`). Repository git+https://github.com/oxc-project/oxc.git, `repository.directory` = `npm/oxc-types`.
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: packaging_metadata
- one_command_rebuild: `git clone --depth 1 https://github.com/oxc-project/oxc && cd oxc && git fetch --depth 1 origin fb1f146b8c52beeda053eca28fc0cf0fb48b7c9d && git checkout FETCH_HEAD && (cd npm/oxc-types && npm pack)`
- diff_summary: `types.d.ts` is byte-identical to the published file, so the generated types reproduce exactly. The remaining differences are publisher packaging: the published tarball injects the repo-root `LICENSE` into the package (the `npm/oxc-types` dir has no LICENSE of its own, so a plain `npm pack` omits it) and strips the trailing newline from `package.json`. Diffs: `package.json` changed (trailing newline only; all fields equal); 1 file only-published (`./LICENSE`); 0 only-rebuilt. No source or compiled-code difference.
- evidence: published tarball sha256=6d2ab02c3c09e8389800dd64a941d4a5225e97c5c9431c7ecf942ac00ab95d54; rebuilt tarball sha256=6b022332e8bf90362247ccfa3578cb165ef6d21a874902d35a8387d85b897f10. Published 4 files, rebuilt 3. Per-file: `./types.d.ts` sha256=b11bd2a0f5460f85c58a6aa03788f55539191901aceeb9e2153d768c4b551fb3 on BOTH sides (identical); `./package.json` pub sha256=08f7bd324223ba36460cddf1685398f7fb88b3ef502c7be6967bf623eab183cb vs rebuilt sha256=1069f59d472d53f199c7f7e27cc21559046d1999ad19964557bfa4c03447d116 (differ only by trailing `\n`); only-published = {./LICENSE sha256=95ced5ecf1133fbf41d409b5555c86c344f83f3b019926057ddbc07cfdcc27b3, byte-identical to the repo-root LICENSE}. Published `dist.integrity` (sha512) verified.
- recheck_hint: clone oxc at fb1f146b8c52beeda053eca28fc0cf0fb48b7c9d, `(cd npm/oxc-types && npm pack)`; extract both tarballs and `sha256sum` each file. Expect `types.d.ts` equal; only `package.json` (trailing newline) differs plus missing `LICENSE` on the rebuilt side.
