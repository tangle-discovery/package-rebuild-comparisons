# pyparsing 3.3.4 - source_tag_mismatch
- source_ref: `https://github.com/pyparsing/pyparsing@3.3.4`
- published sdist `pyparsing-3.3.4.tar.gz` sha256 `dc235457bb2f8ec8dd7c902195634c4287a65c7a8cd616570a530538299fc260` (verified True)
- rebuilt `pyparsing-3.3.3.tar.gz` sha256 `d49e35f67d8ca4279bf6cbf8ed0c7f22615914980b6ac2fafe46692e26cc1b63`; rebuilt=yes identical=no
- files pub=218 reb=278; only_published=['examples/httpServerLogParser.py', 'tests/test_iceberg_test_cases.py']; only_rebuilt=['docs/pyparsing_classes.md', 'examples/TAP_diagram.html', 'examples/TAP_diagram.png', 'examples/adventure_game_parser_diagram.html', 'examples/adventure_game_parser_diagram.png', 'examples/antlr_grammar_diagram.html', 'examples/antlr_grammar_diagram.png', 'examples/apicheck_diagram.html', '...+54 more']
- content_differs(25): ['CHANGES', 'CONTRIBUTING.md', 'PKG-INFO', 'examples/parse_python_value.py', 'examples/regex_inverter/index.html', 'examples/simpleBool.py', 'examples/simpleSQL.py', 'examples/tiny/README.md', '...+17 more']; code_differs(17): ['examples/parse_python_value.py', 'examples/simpleBool.py', 'examples/simpleSQL.py', 'examples/tiny/tiny_ast.py', 'examples/tiny/tiny_parser.py', 'pyparsing/__init__.py', 'pyparsing/common.py', 'pyparsing/core.py', '...+9 more']
- tar mtimes differing=215; uid/gid differing=0
- refinement: code_differs -> source_tag_mismatch (pub_version=3.3.4, rebuilt_version=3.3.3, eol_only=False, cython=False, scm=False, commit_id=False)
- one-command rebuild: `git clone --branch 3.3.4 https://github.com/pyparsing/pyparsing pyparsing && cd pyparsing && python -m build --sdist`
- oss_rebuild_attestation: attested:3.3.4rc1(ArtifactEquivalence)
