# isodate 0.7.2 - toolchain_version
- source_ref: `https://github.com/gweis/isodate@0.7.2`
- published sdist `isodate-0.7.2.tar.gz` sha256 `4cd1aa0f43ca76f4a6c6c0292a85f40b35ec2e43e315b59f06e6d32171a953e6` (verified True)
- rebuilt `isodate-0.7.2.tar.gz` sha256 `cc895deb60ed5aa81bb15fef1c8a0e5ce71d3a0f97046d84bd75d64c58c3e285`; rebuilt=yes identical=no
- files pub=33 reb=35; only_published=[]; only_rebuilt=['src/isodate.egg-info/scm_file_list.json', 'src/isodate.egg-info/scm_version.json']
- content_differs(4): ['PKG-INFO', 'src/isodate.egg-info/PKG-INFO', 'src/isodate.egg-info/SOURCES.txt', 'src/isodate/version.py']; code_differs(1): ['src/isodate/version.py']
- tar mtimes differing=33; uid/gid differing=33
- refinement: code_differs -> toolchain_version (pub_version=0.7.2, rebuilt_version=0.7.2, eol_only=False, cython=False, scm=True, commit_id=False)
- one-command rebuild: `git clone --branch 0.7.2 https://github.com/gweis/isodate isodate && cd isodate && python -m build --sdist`
- oss_rebuild_attestation: attested:0.7.2(ArtifactEquivalence)
