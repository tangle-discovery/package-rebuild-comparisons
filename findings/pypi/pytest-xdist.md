# pytest-xdist 3.9.0 - build_environment
- source_ref: `https://github.com/pytest-dev/pytest-xdist@v3.9.0`
- published sdist `pytest_xdist-3.9.0.tar.gz` sha256 `be6fc4abb8221993f209b7b10ff02a00c98c42b14cf891b917bd56910ac2d1c8` (verified True)
- rebuilt `pytest_xdist-3.9.0.tar.gz` sha256 `6c45522a8ec158b59c6b608ab6f91eccd0f63b8b60d8ecdbdbe8a8928c08075a`; rebuilt=yes identical=no
- files pub=72 reb=73; only_published=[]; only_rebuilt=['src/pytest_xdist.egg-info/scm_version.json']
- content_differs(2): ['src/pytest_xdist.egg-info/SOURCES.txt', 'src/xdist/_version.py']; code_differs(1): ['src/xdist/_version.py']
- tar mtimes differing=72; uid/gid differing=72
- refinement: code_differs -> build_environment (pub_version=3.9.0, rebuilt_version=3.9.0, eol_only=False, cython=False, scm=False, commit_id=True)
- one-command rebuild: `git clone --branch v3.9.0 https://github.com/pytest-dev/pytest-xdist pytest-xdist && cd pytest-xdist && python -m build --sdist`
- oss_rebuild_attestation: attested:3.8.0(ArtifactEquivalence)
