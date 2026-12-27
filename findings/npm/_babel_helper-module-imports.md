# npm divergence finding - @babel/helper-module-imports@8.1.5

- package: @babel/helper-module-imports
- version: 8.1.5
- source_ref: 7229ee5465f02b8d512139b57707399ee32f0df1 (npm provenance `gitCommit`, workflow ref `refs/heads/main`; registry `gitHead` is null)
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: packaging_metadata
- one_command_rebuild: `git clone --branch v8.1.8 --depth 1 https://github.com/babel/babel.git babel && cd babel && make bootstrap && make prepublish-build && (cd packages/babel-helper-module-imports && npm pack --pack-destination /tmp)`
- diff_summary: 5 files each side; 0 only-published, 0 only-rebuilt, 1 changed (`./package.json`). `lib/index.js` and `lib/index.d.ts` byte-identical. Only `package.json` differs: `workspace:^` specifiers rewritten to concrete ranges (`^8.1.5`). `git diff 7229ee54..72a920cd` for this package touches only `package.json` (version field); `src` is unchanged.
- evidence:
  - published sha256: 7ef830c2cb337a6033a7711732c99eda1a09e904d0a36015ceea104b0fe8d015
  - rebuilt sha256: fc59064cab21fadf76ae88f468943e2a6ef182f722e661754ead3679260d9127
  - integrity (sha512) verified: yes
  - per-file diff (changed): `./package.json` only (deps `@babel/traverse`, `@babel/types`, `@babel/core`).
  - lib hashes equal: `lib/index.js` 92f19c10..., `lib/index.d.ts` 57ecd86b... on both sides.
- recheck_hint: fresh clone at 7229ee54 or tag v8.1.8 (same `src`), `make bootstrap && make prepublish-build`, `npm pack packages/babel-helper-module-imports`, extract and `sha256sum` both trees; expect only `package.json`.
