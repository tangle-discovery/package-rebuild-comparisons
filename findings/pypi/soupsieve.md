# soupsieve 4.1.5 - source_tag_mismatch
- source_ref: `https://github.com/facelessuser/soupsieve@4.1.5`
- published sdist `soupsieve-4.1.5.tar.gz` sha256 `ecf116ecab8a6e45683751760e7b0808a830695ee0323ccb297bb25cb2f40646` (verified True)
- rebuilt `soupsieve-4.1.4.tar.gz` sha256 `8e4e2adbf5474793aa67d3678977e5259e5248bc93b17dd9591a416cba2053aa`; rebuilt=yes identical=no
- files pub=134 reb=134; only_published=[]; only_rebuilt=[]
- content_differs(2): ['PKG-INFO', 'soupsieve/__meta__.py']; code_differs(1): ['soupsieve/__meta__.py']
- tar mtimes differing=0; uid/gid differing=0
- refinement: code_differs -> source_tag_mismatch (pub_version=4.1.5, rebuilt_version=4.1.4, eol_only=False, cython=False, scm=False, commit_id=False)
- one-command rebuild: `git clone --branch 4.1.5 https://github.com/facelessuser/soupsieve soupsieve && cd soupsieve && python -m build --sdist`
- oss_rebuild_attestation: attested:4.1.4(ArtifactEquivalence)
