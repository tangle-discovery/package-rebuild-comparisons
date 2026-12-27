# npm divergence finding - @babel/helper-compilation-targets@8.1.5

- package: @babel/helper-compilation-targets
- version: 8.1.5
- source_ref: 7229ee5465f02b8d512139b57707399ee32f0df1 (npm provenance `gitCommit`, workflow ref `refs/heads/main`; registry `gitHead` is null)
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: packaging_metadata
- one_command_rebuild: `git clone --branch v8.1.8 --depth 1 https://github.com/babel/babel.git babel && cd babel && make bootstrap && make prepublish-build && (cd packages/babel-helper-compilation-targets && npm pack --pack-destination /tmp)`
- diff_summary: 5 files each side; 0 only-published, 0 only-rebuilt, 1 changed (`./package.json`). Compiled artifact (`lib/index.js`, `lib/index.d.ts`) byte-identical. Only `package.json` differs: `workspace:^` / `catalog:` specifiers rewritten to concrete ranges at publish. Verified `git diff 7229ee54..72a920cd` for this package changes only the `version` field and a test spec (no `src`/`lib` change), so the build at tag `v8.1.8` reproduces the published lib.
- evidence:
  - published sha256: 1e7e17c52df11e4cff65d6e59765e23c148cf5fe86e570246e6ac2031b81840d
  - rebuilt sha256: 1f462645b1c224e641ffd7997a6550fa3930b746d6fc9f3a2d48da448c78516c
  - integrity (sha512) verified: yes
  - per-file diff (changed): `./package.json` only (deps `@babel/compat-data`, `@babel/helper-validator-option`, `flru`, `verkit`, `@babel/helper-plugin-test-runner`).
  - lib hashes equal: `lib/index.js` 87a622fe..., `lib/index.d.ts` a0944250... on both sides.
- recheck_hint: fresh clone at 7229ee54 (or tag v8.1.8, whose `packages/babel-helper-compilation-targets/src` is identical), `make bootstrap && make prepublish-build`, `npm pack packages/babel-helper-compilation-targets`, extract and `sha256sum` both trees; expect only `package.json`.
