autoreconf -fvi &&

export NSS_CFLAGS="$(pkg-config --cflags nss) -Wno-pedantic"
OPTS+=" --disable-static --enable-files --disable-ripemd160"

default_build
