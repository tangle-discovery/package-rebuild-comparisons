# npm divergence finding - @babel/helpers@8.1.8

- package: @babel/helpers
- version: 8.1.8
- source_ref: 72a920cdb4d4f07bd9990840ac0b0280830967c1 (npm provenance `gitCommit`, workflow ref `refs/tags/v8.1.8`; registry `gitHead` is null)
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: packaging_metadata
- one_command_rebuild: `git clone --branch v8.1.8 --depth 1 https://github.com/babel/babel.git babel && cd babel && make bootstrap && make prepublish-build && (cd packages/babel-helpers && npm pack --pack-destination /tmp)`
- diff_summary: 5 files each side; 0 only-published, 0 only-rebuilt, 1 changed (`./package.json`). The compiled artifact (`lib/index.js`, `lib/index.d.ts`) is byte-identical. The only difference is publish-time rewriting of dependency specifiers in `package.json`: source `workspace:^` / `catalog:dev` -> published concrete ranges (`^8.1.5`, `^8.1.8`, `^0.14.0`, `^5.46.2`).
- evidence:
  - published sha256: 8ea664441132375f7b491b606884b2018e4f35037cb970e83e13dbbebe756397
  - rebuilt sha256: d9631e3fea5def0ece0b0fe15018988a8a5261e6b9100cbee51149f137b29e5c
  - integrity (sha512) verified: yes
  - per-file diff (changed): `./package.json` only; `jq -S` diff shows dependency specifier rewrites, `version` 8.1.8 == 8.1.8.
  - lib hashes equal: pub `lib/index.js` 5395f2e3..., reb identical; `lib/index.d.ts` cbf76bb1... identical.
- recheck_hint: fresh clone at 72a920cd, run `make bootstrap && make prepublish-build` (babel monorepo, yarn 4 via the pinned `.yarn/releases/yarn-4.19.0.cjs`), `npm pack packages/babel-helpers`, extract both tarballs, `sha256sum` every file, diff changed paths. Expect only `package.json`.
