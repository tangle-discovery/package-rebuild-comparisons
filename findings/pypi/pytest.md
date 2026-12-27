# pytest 9.2.0 - build_environment
- source_ref: `https://github.com/pytest-dev/pytest@9.2.0`
- published sdist `pytest-9.2.0.tar.gz` sha256 `97c4f3b1f3c7414aa36465e09b8220f1d03627993bd51b1282e193753c80557b` (verified True)
- rebuilt `pytest-9.2.0.tar.gz` sha256 `787dd6565a689f560bfd4597f112a212b2bc24b31d15b4b34799cc7be2ee6d78`; rebuilt=yes identical=no
- files pub=646 reb=647; only_published=[]; only_rebuilt=['src/pytest.egg-info/scm_version.json']
- content_differs(2): ['src/_pytest/_version.py', 'src/pytest.egg-info/SOURCES.txt']; code_differs(1): ['src/_pytest/_version.py']
- tar mtimes differing=646; uid/gid differing=646
- refinement: code_differs -> build_environment (pub_version=9.2.0, rebuilt_version=9.2.0, eol_only=False, cython=False, scm=False, commit_id=True)
- one-command rebuild: `git clone --branch 9.2.0 https://github.com/pytest-dev/pytest pytest && cd pytest && python -m build --sdist`
- oss_rebuild_attestation: attested:8.4.1(ArtifactEquivalence)
