OPTS+=" -DCMAKE_BUILD_TYPE=RELEASE \
        -DCMAKE_INSTALL_PREFIX=/usr \
        -DBUILD_SHARED_LIBS=ON \
        -DgRPC_INSTALL=ON \
        -DCMAKE_CXX_STANDARD=17 \
        -DCMAKE_SKIP_INSTALL_RPATH=ON \
        -DgRPC_PROTOBUF_PROVIDER=package \
        -DgRPC_SSL_PROVIDER=package \
        -DgRPC_ABSL_PROVIDER=package \
        -DgRPC_ZLIB_PROVIDER=package \
        -DgRPC_RE2_PROVIDER=package \
        -DgRPC_CARES_PROVIDER=package \
        -Wno-dev"

# GitHub source archives ship empty placeholder directories for git submodules.
# gRPC's CMake only downloads third_party/grpc-proto when the directory is absent,
# so remove the empty placeholder to let it fetch the pinned, SHA256-verified archive.
rmdir third_party/grpc-proto 2>/dev/null || true

cmake -B $MODULE-$VERSION -G Ninja $OPTS &&
cmake --build $MODULE-$VERSION

prepare_install &&
cmake --install $MODULE-$VERSION
