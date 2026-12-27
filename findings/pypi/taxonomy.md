# PyPI cause taxonomy

Total packages 200; rebuilt 158; byte-for-byte identical 23; marked different 135; no comparison 42.

| cause_class | count | definition |
|---|---|---|
| file_set_differs | 62 | different set of files (build-backend/MANIFEST includes different files); reproduced under isolated build |
| nondeterminism_timestamp | 34 | all file contents identical; only archive member mtimes / uid-gid / gzip mtime differ |
| packaging_metadata | 28 | only generated metadata differs (PKG-INFO, *.egg-info, SOURCES.txt) |
| rebuilt_identical | 23 | rebuilt sdist byte-for-byte identical to published |
| build_failed | 17 | clone ok but sdist build failed with declared backend |
| tag_not_found | 12 | no matching git tag for the published version |
| no_source_ref | 11 | no repository URL in PyPI project_urls |
| toolchain_version | 4 | generated code/version file from a different build tool (Cython 3.3.x vs 3.2.8; setuptools-scm vs vcs-versioning) |
| source_tag_mismatch | 3 | git tag the registry points at does not correspond to the published artifact's source (version/commit differs) |
| build_environment | 2 | built from git checkout vs from sdist (VCS version/commit-id files differ) |
| compare_failed | 1 |  |
| clone_failed | 1 | git clone at tag failed |
| no_sdist | 1 | no sdist published on PyPI |
| line_endings | 1 | code files differ only by CRLF vs LF |
