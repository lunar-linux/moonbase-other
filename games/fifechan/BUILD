# 0.2.0 defaults to vcpkg for dependencies; use the system modules instead.
# Tests/examples need Catch2, SDL3_mixer and PNG which are not module deps.
OPTS+=" -DUSE_VCPKG=FALSE \
        -DFIFEGUI_TESTS=OFF \
        -DFIFEGUI_EXAMPLES=OFF"

default_cmake_build
