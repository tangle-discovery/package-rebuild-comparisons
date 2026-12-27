# Cause taxonomy - shared across registries

Pinned 2026-12-19. Three registries x top 200 = 600 packages. Counts are per registry; harmonized classes map the registry-specific classes (findings/<registry>/taxonomy.md) onto one scheme. "code differs" is reserved for a same-path file-level diff that shows code attributable to the package; container, metadata and build differences are not code differences.

| cause class | npm | pypi | crates-io | total | definition |
|---|---|---|---|---|---|
| rebuilt_identical | 65 | 23 | 74 | 162 | published artifact reproduced byte-for-byte from the registry-pointed source ref |
| container_only_metadata | 32 | 34 | 10 | 76 | extracted file tree byte-identical (per-file sha256 equal); only container framing/archive metadata differs (gzip XFL/OS, tar member mtime/order, uid/gid, wheel member mtimes) |
| packaging_or_build_artifact | 101 | 90 | 1 | 192 | published artifact ships build outputs / generated files / a manifest not reproducible by packing the tagged source |
| toolchain_version | 0 | 4 | 19 | 23 | packer/compiler/build-backend version changes the artifact (npm packer, Cython, cargo) |
| dependency_version | 0 | 0 | 94 | 94 | embedded lockfile / dependency resolution differs (crates re-resolve against the live index) |
| source_ref_mismatch | 0 | 3 | 1 | 4 | the tagged/recorded source ref does not correspond to the published artifact; same-path code differs |
| line_endings | 0 | 1 | 1 | 2 | files differ only CRLF vs LF |
| no_source_ref | 0 | 11 | 0 | 11 | registry metadata publishes no source URL |
| tag_not_found | 0 | 12 | 0 | 12 | no git tag matches the published version |
| build_failed_or_not_attempted | 2 | 20 | 0 | 22 | rebuild not completed (build/clone failure, no sdist, or blocked) |
| build_environment | 0 | 2 | 0 | 2 | artifact records git-vs-sdist build provenance |
| code_differs | 0 | 0 | 0 | 0 | a same-path file-level diff shows code attributable to the package |
| **total** | **200** | **200** | **200** | **600** | |

## Notes
- The tables assign no rows to the class code_differs. Every case initially flagged code_differs traced to a non-code cause: a build output vs source tree, a packer/backend version, a lockfile, or a source ref that predates the release.
- npm packaging_or_build_artifact (101) = published_has_extra_files 58 + source_has_extra_files 20 + manifest_version_mismatch 13 (published package.json version differs from the git tree at source_ref) + artifact_built_not_in_source 7 + other packaging_metadata 3.
- PyPI packaging_or_build_artifact (90) = file_set_differs 62 + packaging_metadata 28. PyPI build_failed_or_not_attempted (20) = build_failed 17 + compare_failed 1 + clone_failed 1 + no_sdist 1.
- container_only_metadata corresponds to npm compression_metadata, PyPI nondeterminism_timestamp, crates compression_metadata: byte-identical content, non-reproducible container.
- Per-registry source classes: findings/npm/taxonomy.md, findings/pypi/taxonomy.md, findings/crates/taxonomy.md.
