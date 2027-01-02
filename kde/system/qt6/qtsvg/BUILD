export LANG='en_US.UTF-8'

OPTS+=" -DCMAKE_BUILD_TYPE=Release \
        -DFEATURE_optimize_full=ON \
        -DCMAKE_INSTALL_PREFIX=/usr/lib \
        -DINSTALL_BINDIR=qt6/bin \
        -DINSTALL_PUBLICBINDIR=bin \
        -DINSTALL_LIBEXECDIR=qt6/bin \
        -DINSTALL_LIBDIR=qt6 \
        -DINSTALL_DOCDIR=share/doc/qt6 \
        -DINSTALL_ARCHDATADIR=qt6 \
        -DINSTALL_DATADIR=share/qt6 \
        -DINSTALL_INCLUDEDIR=include/qt6 \
        -DINSTALL_MKSPECSDIR=qt6/mkspecs \
        -DCMAKE_PREFIX_PATH=/usr/lib/qt6/cmake \
        -DBUILD_WITH_PCH=OFF \
        -DFEATURE_mimetype_database=OFF \
        -Wno-dev"

cmake -B $MODULE-$VERSION -S . -G Ninja $OPTS &&
cmake --build $MODULE-$VERSION &&
prepare_install &&
cmake --install $MODULE-$VERSION
