# npm cause taxonomy - proposed classes with counts

Registry: npm (top 200, pinned 2026-12-19).

Classification rule (shared): `code_differs` ONLY when a file-level diff shows source/compiled code. Most divergences are build/packaging/metadata, not tampering. Mapping to the shared taxonomy is given per class.

| npm cause_class | count | shared-taxonomy family | definition |
|---|---|---|---|
| rebuilt_identical | 65 | rebuilt_identical | published tarball sha256 == rebuilt tarball sha256 (byte-for-byte reproducible from source_ref) |
| published_has_extra_files | 58 | packaging_metadata | published tarball contains files absent from the git tree at source_ref (built `dist`/`lib` outputs not committed, or files pruned from git) -> not reproducible by pack from tagged source |
| compression_metadata | 32 | compression_metadata | extracted file tree identical (per-file sha256 equal); only the container bytes differ (gzip header XFL/OS, tar member order/mtime) |
| source_has_extra_files | 20 | packaging_metadata | `npm pack` of the source tree includes files the published tarball excludes (publisher used a different files field / .npmignore / publish tooling) |
| manifest_version_mismatch | 13 | packaging_metadata | published package.json differs from the git tree at source_ref (typically the version field: gitHead predates the release version bump) |
| artifact_built_not_in_source | 7 | packaging_metadata | a same-path file differs because the published file is a build output (compiled/minified) while the git tree at source_ref holds the source |
| packaging_metadata | 3 | packaging_metadata | other manifest/metadata-only difference |
| not_attempted | 2 | not_attempted | rebuild could not be completed (blocker recorded) |

## Headline
- 65 of 200 reproduce byte-for-byte from their registry-pointed source ref.
- 32 more have byte-identical CONTENT (tree_equal) but a different container; cause is gzip/tar metadata, not code.
- 101 differ in file set / manifest: the published artifact is not reproduced by packing the tagged source (build outputs absent from git, publish-time version bump, or file-selection).
- **0 packages show `code_differs`**: no same-path source/compiled-code difference attributable to the package itself. The apparent code differences (react, react-dom, nanoid, tailwindcss, typescript) are published build outputs vs the source tree, i.e. build artifacts, not tampering.
- Not attempted/failed: acorn, tinyglobby.
