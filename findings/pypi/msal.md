# msal 1.40.0 - line_endings
- source_ref: `https://github.com/AzureAD/microsoft-authentication-library-for-python@v1.40.0`
- published sdist `msal-1.40.0.tar.gz` sha256 `333d1bd95a4cf81034b187b96077db46d7e501a2e4eb3ccad10e3d842ea92b8b` (verified True)
- rebuilt `msal-1.40.0.tar.gz` sha256 `628dba0c441a598bb738e41c26acb2ae469b17bb7604de3420d5e8a96a8b76a0`; rebuilt=yes identical=no
- files pub=63 reb=127; only_published=[]; only_rebuilt=['.Pipelines/CI-AND-RELEASE-PIPELINES.md', '.Pipelines/credscan-exclusion.json', '.Pipelines/pipeline-publish.yml', '.Pipelines/template-pipeline-stages.yml', '.Pipelines/tsaConfig.json', '.config/tsaoptions.json', '.github/ISSUE_TEMPLATE/bug_report.md', '.github/ISSUE_TEMPLATE/feature_request.yaml', '...+56 more']
- content_differs(60): ['LICENSE', 'PKG-INFO', 'README.md', 'msal.egg-info/PKG-INFO', 'msal.egg-info/SOURCES.txt', 'msal/__init__.py', 'msal/__main__.py', 'msal/application.py', '...+52 more']; code_differs(54): ['msal/__init__.py', 'msal/__main__.py', 'msal/application.py', 'msal/auth_scheme.py', 'msal/authority.py', 'msal/broker.py', 'msal/cloudshell.py', 'msal/exceptions.py', '...+46 more']
- tar mtimes differing=63; uid/gid differing=63
- refinement: code_differs -> line_endings (pub_version=1.40.0, rebuilt_version=1.40.0, eol_only=True, cython=False, scm=False, commit_id=False)
- one-command rebuild: `git clone --branch v1.40.0 https://github.com/AzureAD/microsoft-authentication-library-for-python msal && cd msal && python -m build --sdist`
- oss_rebuild_attestation: attested:1.38.0rc1(ArtifactEquivalence)
