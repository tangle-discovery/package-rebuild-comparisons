# uvloop 0.24.0 - build_failed
- source_ref: `https://github.com/MagicStack/uvloop@v0.24.0`
- published sdist `uvloop-0.24.0.tar.gz` sha256 `5249873ab53a31c2593c5edcfe0cbb334c733b3f15740e0b8576bb3b66c7ce3b` (verified True)
- rebuilt `-` sha256 `-`; rebuilt=no identical=na
- rebuild not completed: build_failed error=n_command
    cmd_obj.run()
  File "<string>", line 63, in run
  File "<string>", line 51, in _libuv_autogen
RuntimeError: the libuv submodule has not been chec
- one-command rebuild: `git clone --branch v0.24.0 https://github.com/MagicStack/uvloop uvloop && cd uvloop && python -m build --sdist`
- oss_rebuild_attestation: none
