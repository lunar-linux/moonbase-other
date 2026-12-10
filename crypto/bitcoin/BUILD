CXXFLAGS+=" -DBOOST_VARIANT_USE_RELAXED_GET_BY_DEFAULT=1"

# Bitcoin Core 32.x switched from autotools to CMake. The old
# --disable-tests/--with-incompatible-bdb switches no longer exist; the
# Berkeley DB wallet was removed in favour of SQLite, and the Qt GUI needs
# Qt6 which moonbase does not provide yet.
CMAKE_OPTS+=" -DBUILD_TESTS=OFF \
              -DBUILD_GUI=OFF \
              -DENABLE_WALLET=OFF \
              -DENABLE_IPC=OFF"

cmake -B build -S . $CMAKE_OPTS &&
cmake --build build &&

prepare_install &&
cmake --install build
