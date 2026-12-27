# httptools 0.9.0 - toolchain_version
- source_ref: `https://github.com/MagicStack/httptools@v0.9.0`
- published sdist `httptools-0.9.0.tar.gz` sha256 `d484ebb7e3a3f3597b0f645fbd1b85633674ca808c1f5ba11c2caf7c66f5c8b6` (verified True)
- rebuilt `httptools-0.9.0.tar.gz` sha256 `75901521e02bfd42cbfeb629d185ff6c9a9bf5b9220c95a36ea8d73b6e57fd4f`; rebuilt=yes identical=no
- files pub=43 reb=38; only_published=['vendor/http-parser/LICENSE-MIT', 'vendor/http-parser/README.md', 'vendor/http-parser/bench.c', 'vendor/http-parser/contrib/parsertrace.c', 'vendor/http-parser/contrib/url_parser.c', 'vendor/http-parser/http_parser.c', 'vendor/http-parser/http_parser.h', 'vendor/http-parser/test.c', '...+7 more']; only_rebuilt=['.github/RELEASING.rst', '.github/release_log.py', '.github/workflows/release.yml', '.github/workflows/tests.yml', '.gitignore', '.gitmodules', 'Makefile', 'httptools/parser/.gitignore', '...+2 more']
- content_differs(5): ['PKG-INFO', 'httptools.egg-info/PKG-INFO', 'httptools.egg-info/SOURCES.txt', 'httptools/parser/parser.c', 'httptools/parser/url_parser.c']; code_differs(2): ['httptools/parser/parser.c', 'httptools/parser/url_parser.c']
- tar mtimes differing=28; uid/gid differing=28
- refinement: code_differs -> toolchain_version (pub_version=0.9.0, rebuilt_version=0.9.0, eol_only=False, cython=True, scm=False, commit_id=False)
- one-command rebuild: `git clone --branch v0.9.0 https://github.com/MagicStack/httptools httptools && cd httptools && python -m build --sdist`
- oss_rebuild_attestation: none
