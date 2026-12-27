# sympy 1.14.0 - source_tag_mismatch
- source_ref: `https://github.com/sympy/sympy@1.14.0`
- published sdist `sympy-1.14.0.tar.gz` sha256 `d3d3fe8df1e5a0b42f0e7bdf50541697dbe7d23746e894990c030e2b05e72517` (verified True)
- rebuilt `sympy-1.15.0.dev0.tar.gz` sha256 `402a38fec4c8d296951a6a098862e576783a2568ca08f1c922193e1cb4dd2ead`; rebuilt=yes identical=no
- files pub=1977 reb=2042; only_published=[]; only_rebuilt=['.ci/README.rst', '.ci/blacklisted.json', '.ci/durations.json', '.ci/generate_durations_log.sh', '.ci/parse_durations_log.py', '.circleci/config.yml', '.editorconfig', '.flake8', '...+57 more']
- content_differs(45): ['PKG-INFO', 'doc/Dockerfile.htmldoc', 'doc/commit_hash.txt', 'doc/src/_static/custom.css', 'doc/src/explanation/active-deprecations.md', 'doc/src/guides/assumptions.rst', 'doc/src/tutorials/intro-tutorial/solvers.rst', 'isympy.py', '...+37 more']; code_differs(34): ['isympy.py', 'setup.py', 'sympy/core/assumptions.py', 'sympy/core/assumptions_generated.py', 'sympy/core/basic.py', 'sympy/core/expr.py', 'sympy/core/tests/test_arit.py', 'sympy/core/tests/test_assumptions.py', '...+26 more']
- tar mtimes differing=1977; uid/gid differing=1977
- refinement: code_differs -> source_tag_mismatch (pub_version=1.14.0, rebuilt_version=1.15.0.dev0, eol_only=False, cython=False, scm=False, commit_id=False)
- one-command rebuild: `git clone --branch 1.14.0 https://github.com/sympy/sympy sympy && cd sympy && python -m build --sdist`
- oss_rebuild_attestation: attested:1.9rc1(ArtifactEquivalence)
