CXXFLAGS+=" -DBOOST_VARIANT_USE_RELAXED_GET_BY_DEFAULT=1"

# Bitcoin Core 32.x switched from autotools to CMake, so the module uses CMake
# switches now. Tests and the multiprocess daemon are not built, the wallet lost
# its Berkeley DB backend and the Qt GUI would need Qt6, which moonbase does not
# provide yet.
OPTS+=" -DCMAKE_INSTALL_PREFIX=/usr \
        -DCMAKE_BUILD_TYPE=Release \
        -DBUILD_TESTS=OFF \
        -DBUILD_GUI=OFF \
        -DENABLE_WALLET=OFF \
        -DENABLE_IPC=OFF"

cmake -B build -S . $OPTS &&
cmake --build build -j $MAKES &&

prepare_install &&
cmake --install build
