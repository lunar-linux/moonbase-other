# polybar calls into freetype directly but never links it: it relies on the
# transitive dependency that older cairo releases declared in cairo-fc.pc.
OPTS+=" -DBUILD_DOC=OFF \
        -DSPHINX_FLAGS= \
        -DCMAKE_EXE_LINKER_FLAGS=-lfreetype"

CXX=/usr/bin/clang++
CXXFLAGS+=" -include cstdint"

default_cmake_build
