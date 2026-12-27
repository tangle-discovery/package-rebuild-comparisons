# grpcio 1.86.1 - toolchain_version
- source_ref: `https://github.com/grpc/grpc@v1.86.1`
- published sdist `grpcio-1.86.1.tar.gz` sha256 `46458eb6eb1e12552f14fd6ef2d69cab1829828072553d41feb0ba4ec0128ce8` (verified True)
- rebuilt `grpcio-1.86.1.tar.gz` sha256 `b2587256e173a6f62f24d3d76fdb42b296beca1f9f5559b329c8e67253e1b53f`; rebuilt=yes identical=no
- files pub=5709 reb=10765; only_published=['third_party/abseil-cpp/absl/abseil.podspec.gen.py', 'third_party/abseil-cpp/absl/algorithm/algorithm.h', 'third_party/abseil-cpp/absl/algorithm/algorithm_test.cc', 'third_party/abseil-cpp/absl/algorithm/container.h', 'third_party/abseil-cpp/absl/algorithm/container_test.cc', 'third_party/abseil-cpp/absl/base/attributes.h', 'third_party/abseil-cpp/absl/base/attributes_test.cc', 'third_party/abseil-cpp/absl/base/bit_cast_test.cc', '...+2692 more']; only_rebuilt=['.bazelci/presubmit.yml', '.bazelignore', '.bazelrc', '.bazelversion', '.bcr/metadata.template.json', '.bcr/presubmit.yml', '.bcr/source.template.json', '.clang-format', '...+7748 more']
- content_differs(2): ['src/python/grpcio/grpc/_cython/cygrpc.cpp', 'src/python/grpcio/grpcio.egg-info/SOURCES.txt']; code_differs(1): ['src/python/grpcio/grpc/_cython/cygrpc.cpp']
- tar mtimes differing=3009; uid/gid differing=3009
- refinement: code_differs -> toolchain_version (pub_version=1.86.1, rebuilt_version=1.86.1, eol_only=False, cython=True, scm=False, commit_id=False)
- one-command rebuild: `git clone --branch v1.86.1 https://github.com/grpc/grpc grpcio && cd grpcio && python -m build --sdist`
- oss_rebuild_attestation: none
