# mpmath 1.4.1 - toolchain_version
- source_ref: `https://github.com/mpmath/mpmath@1.4.1`
- published sdist `mpmath-1.4.1.tar.gz` sha256 `efd6d1b75f09d69524a67609949812668b28e81ecbfe0ab449ced8c13e92642e` (verified True)
- rebuilt `mpmath-1.4.1.tar.gz` sha256 `a71e28046586a30d269b28231b93a702673e4460791e9ed01836014762048366`; rebuilt=yes identical=no
- files pub=257 reb=259; only_published=[]; only_rebuilt=['mpmath.egg-info/scm_file_list.json', 'mpmath.egg-info/scm_version.json']
- content_differs(2): ['mpmath.egg-info/SOURCES.txt', 'mpmath/_version.py']; code_differs(1): ['mpmath/_version.py']
- tar mtimes differing=257; uid/gid differing=257
- refinement: code_differs -> toolchain_version (pub_version=1.4.1, rebuilt_version=1.4.1, eol_only=False, cython=False, scm=True, commit_id=True)
- one-command rebuild: `git clone --branch 1.4.1 https://github.com/mpmath/mpmath mpmath && cd mpmath && python -m build --sdist`
- oss_rebuild_attestation: attested:1.5.0a2(ArtifactEquivalence)
