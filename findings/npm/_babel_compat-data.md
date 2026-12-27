# npm divergence finding - @babel/compat-data@8.1.7

- package: @babel/compat-data
- version: 8.1.7
- source_ref: 606c74f2c76129abd5ac16681da5271a9802c22e (npm provenance `gitCommit`, workflow ref `refs/tags/v8.1.7`; registry `gitHead` is null)
- rebuilt: yes
- identical: no
- file_level: files_differ
- cause_class: packaging_metadata
- one_command_rebuild: `git clone --branch v8.1.8 --depth 1 https://github.com/babel/babel.git babel && cd babel && make bootstrap && make prepublish-build && (cd packages/babel-compat-data && npm pack --pack-destination /tmp)`
- diff_summary: 7 files each side; 0 only-published, 0 only-rebuilt, 1 changed (`./package.json`). All four generated `data/*.json` files (native-modules, overlapping-plugins, plugin-bugfixes, plugins) are byte-identical. Only `package.json` differs: `core-js-compat: "catalog:"` -> `"^3.48.0"` at publish. `git diff 606c74f2..72a920cd` for this package is empty, so the build at tag v8.1.8 equals the build at the provenance tag v8.1.7.
- evidence:
  - published sha256: c5ef0dd9ef21bef8fc79137314fa3c460c083142e5e3dfdb87e322edba30828d
  - rebuilt sha256: 66f5036de197a03e832d47b1dd776992d11b6a1cff0f3f0b1dd607f668253a95
  - integrity (sha512) verified: yes
  - per-file diff (changed): `./package.json` only (`core-js-compat` specifier).
  - data hashes equal: plugins.json 8c1cf5c4..., plugins/plugin-bugfixes.json 8c1cf5c4.../8c1cf5c4... (all four match on both sides).
- recheck_hint: fresh clone at 606c74f2 (== tag v8.1.7) or v8.1.8, `make bootstrap && make prepublish-build`, `npm pack packages/babel-compat-data`, extract and `sha256sum` both trees; expect only `package.json`.
