OPTS+=" -DCMAKE_INSTALL_PREFIX=/usr \
        -DCMAKE_INSTALL_LIBDIR=lib \
        -DCMAKE_BUILD_TYPE=Release \
        -DDTLS_SRTP_AVAILABLE=ON \
        -DBUILD_SHARED_LIBS=ON \
        -DDTLS_SRTP_AVAILABLE=ON \
        -DENABLE_OPENSSL=ON \
        -DENABLE_MBEDTLS=OFF \
        -Wno-author"

export CFLAGS="-I/usr/include/mbedtls2"
export LDFLAGS="-Wl,-rpath,/usr/lib/mbedtls2"

cmake -B $MODULE-$VERSION -S . -G Ninja $OPTS &&
cmake --build $MODULE-$VERSION &&

prepare_install
cmake --install $MODULE-$VERSION
